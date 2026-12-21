---
title: 'RKDevTool téléchargement et workflow: Chargeur, partitions et update.img'
description: RKDevTool est la route graphique de Windows pour les opérations du firmware Rockusb. Il est utile pour monter une carte de développement ArmSoM ou reproduire une défaillance clignotante spécifique.
excerpt: RKDevTool est la route graphique de Windows pour les opérations du firmware Rockusb. Il est utile pour monter une carte de développement ArmSoM ou reproduire une défaillance clignotante spécifique.
translation_key: rockchip-tool-rkdevtool
slug: rockchip-tool-rkdevtool
lang: fr
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- Outil RKDev
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![Outil RKDev](/assets/rockchip-tools/flows/rkdevtool-en.svg)

## Manuel d'outil RKDev: partitions, micrologiciels et opérations avancées {#rkdevtool-manual-partitions-firmware-and-advanced-operations}

Cette section combine les manuels chinois/anglais V1.2 2018 avec le manuel chinois V1.0 2021 pour l'outil 2.88. La numérotation n'est pas chronologique : V1.2 n'est pas le document le plus récent. Le paquet lui-même est un instantané avec des notes de sortie 3.37. Les chiffres chinois proviennent d'origines chinoises, d'autres langues de l'original anglais correspondant; les écrans 2021 seulement conservent les étiquettes chinoises. Toutes les fonctions techniques des deux éditions sont traitées ci-dessous.

### 1. Créer, importer et exporter la configuration {#1-create-import-and-export-configuration}

#### 1.1 Créer la configuration à partir du paramètre {#11-create-configuration-from-parameter}

Tout d'abord, confirmez que le paramètre appartient au projet actuel. Cliquez-droit sur la zone de configuration de téléchargement vide et sélectionnez Importer la configuration. La vue suivante montre le menu de l'outil 2.88.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p02-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p02-f01.webp" alt="Importer la configuration dans le menu contextuel" width="894" height="427" style="width:100%;max-width:894px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 1: Configuration d'importation dans le menu contextuel</strong></figcaption>
</figure>

Dans la boîte de dialogue de fichier, sélectionnez `ParameterFile`, puis choisissez le fichier de paramètres du projet. L'outil crée des entrées de téléchargement à partir de sa table de partition.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p02-f02.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p02-f02.webp" alt="Sélectionner ParameterFile avant d'ouvrir la configuration de la partition" width="844" height="673" style="width:100%;max-width:844px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 2: Sélectionner ParameterFile avant d'ouvrir la configuration de la partition</strong></figcaption>
</figure>

Après l'importation, supprimer les entrées inutilisées, attribuer des images aux autres entrées et sélectionner le stockage cible. La sélection de stockage est facultative avec un seul type de stockage. Les valeurs par défaut groupées ne correspondent pas nécessairement au projet. L'entrée d'importation V1.2 2018 ci-dessous utilise différents termes d'interface.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p04-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p04-f01.webp" alt="Importation de configuration de cloisonnement dans V1.2" width="835" height="533" style="width:100%;max-width:835px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 3: Importation de configuration de cloisonnement dans V1.2</strong></figcaption>
</figure>

#### 1.2 Exporter la configuration pour réutiliser {#12-export-the-configuration-for-reuse}

Lorsque la configuration est terminée, faites un clic droit sur la zone de téléchargement et exportez-la sous la forme de `ConfigFile`. Importez ce fichier à la prochaine sortie. V1.2 décrit également le remplacement du répertoire d'outils -`config.cfg` pour charger cette configuration au démarrage.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p05-f02.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p05-f02.webp" alt="Exporter la configuration de partition actuelle" width="835" height="417" style="width:100%;max-width:835px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 4: Exporter la configuration de partition actuelle</strong></figcaption>
</figure>

#### 1.3 Choisissez la configuration de démarrage {#13-choose-the-startup-configuration}

Définissez `DEFAULT_IMAGE_CONFIG` dans `Config.ini` pour choisir le fichier chargé au démarrage. Redémarrez l'outil après avoir enregistré le changement. Le chemin de la figure est un exemple source; utilisez l'emplacement de configuration pour votre projet.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p05-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p05-f01.webp" alt="DEFAULT_IMAGE_CONFIG dans Config.ini" width="757" height="524" style="width:100%;max-width:757px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 5: DEFAULT_IMAGE_CONFIG dans Config.ini</strong></figcaption>
</figure>

### 2. Téléchargement de démarrage versus programmation Loader {#2-boot-download-versus-loader-programming}

#### 2.1 Télécharger le démarrage en mémoire seulement {#21-download-boot-to-memory-only}

Le téléchargement de démarrage dans Maskrom exécute l'initialisation de DDR Loader , et charge usbplug dans DDR sans stockage de périphérique d'écriture. Double-cliquez sur Chargeur sur la première ligne, sélectionnez `LoaderToDDR`, vérifiez l'entrée et exécutez.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p03-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p03-f01.webp" alt="LoaderToDDR charge le code de mise à niveau dans DDR sans stockage de programmation" width="849" height="639" style="width:100%;max-width:849px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 6: LoaderToDDR charge le code de mise à niveau dans DDR sans stockage de programmation</strong></figcaption>
</figure>

Le manuel 2018 V1.2 fournit également une route de fonction avancée: sélectionnez le fichier Boot et cliquez sur Télécharger. Cela charge également Boot dans la mémoire.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p08-f02.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p08-f02.webp" alt="Téléchargement de démarrage à partir de la fonction avancée V1.2" width="795" height="251" style="width:100%;max-width:795px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 7: Téléchargement de démarrage à partir de la fonction avancée V1.2</strong></figcaption>
</figure>

V1.2 offre également `LoaderToDDR` dans la liste déroulante de téléchargement. Les deux routes effectuent le même type de téléchargement de mémoire. Avant de réessayer, redémarrez l'appareil et vérifiez la soudure DDR, SoC, compatibilité Loader et communication USB.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p08-f03.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p08-f03.webp" alt="LoaderToDDR dans la liste de téléchargement V1.2" width="763" height="479" style="width:100%;max-width:763px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 8: ChargeurToDDR dans la liste de téléchargement V1.2</strong></figcaption>
</figure>

#### 2.2 Chargeur de programme persistant {#22-program-loader-persistently}

Pour une programmation persistante, sélectionnez `Loader` sur la première ligne, vérifiez-la et exécutez. Les modes Maskrom et Loader sont tous deux acceptés; l'opération crée IDBlock et écrit le stockage. En plus du DDR, SoC et USB, vérifiez le support flash, le soudage et le drapeau de la puce. Inspectez USB pour les défaillances de communication intermittentes et le côté périphérique pour les défaillances répétables.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p04-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p04-f01.webp" alt="Loader génère IDBlock et écrit le stockage de périphérique" width="894" height="666" style="width:100%;max-width:894px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 9: Chargeur génère IDBlock et écrit le stockage de périphérique</strong></figcaption>
</figure>

### 3. Images de cloisonnement et tableau du périphérique {#3-partition-images-and-the-device-table}

Connectez-vous dans Chargeur/Maskrom, en vérifiant le chargeur pour Maskrom. Sélectionnez le paramètre pour les adresses/dimensions de partition, assignez des images et du stockage, sélectionnez les partitions et exécutez. Ne présumez pas que zéro adresse est correcte. V1.2 offre une table de partition pour lire, analyser et charger la disposition existante du périphérique. Résoudre séparément les fichiers manquants/occupés, les images surdimensionnées et les erreurs USB.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p05-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p05-f01.webp" alt="Exécuter les entrées sélectionnées après vérification des partitions, des chemins d'images et du stockage" width="849" height="638" style="width:100%;max-width:849px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 10: Exécuter les entrées sélectionnées après vérification des partitions, des chemins d'images et du stockage</strong></figcaption>
</figure>

V1.2 nécessite également de vérifier chaque adresse de partition. La figure montre la liste d'un dispositif de Maskrom. Si les adresses n'étaient pas chargées correctement, sélectionnez le fichier de paramètres du projet plutôt que d'utiliser zéro adresse. Utilisez la table de partition du périphérique pour lire, analyser et charger la disposition existante lorsque c'est la disposition prévue.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p06-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p06-f01.webp" alt="V1.2 liste de téléchargement de partition et état du périphérique" width="765" height="525" style="width:100%;max-width:765px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 11: Liste de téléchargement de partitions V1.2 et état du périphérique</strong></figcaption>
</figure>

### 4. Modes de périphériques et appareils multiples {#4-device-modes-and-multiple-devices}

Si vous êtes détecté comme ADB, MSC, MTP ou UVC, utilisez Switch pour entrer dans Rockusb Loader ou Maskrom avant de clignoter. La figure utilise un appareil ADB comme exemple.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p05-f02.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p05-f02.webp" alt="Interrupter un périphérique ADB en mode Rockusb" width="849" height="643" style="width:100%;max-width:849px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 12: Intervertissez un périphérique ADB en mode Rockusb</strong></figcaption>
</figure>

Si l'appareil est déjà en mode Chargeur, utilisez Enter Maskrom dans Advanced Function. Vérifiez à nouveau l'état affiché de l'appareil après avoir commuté.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p06-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p06-f01.webp" alt="Entrez Maskrom dans l'outil 2.88" width="849" height="637" style="width:100%;max-width:849px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 13 : Entrez le maskrom dans l'outil 2.88</strong></figcaption>
</figure>

L'entrée correspondante de la V1.2 2018 est indiquée ci-dessous; elle nécessite également un appareil en mode Chargeur.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p10-f02.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p10-f02.webp" alt="Commutation du chargeur au maskrom en V1.2" width="775" height="452" style="width:100%;max-width:775px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 14: Commutation du chargeur au maskrom dans V1.2</strong></figcaption>
</figure>

Avec plusieurs appareils connectés, sélectionnez la cible dans le menu déroulant avant toute opération ultérieure. Un message de dispositif détecté ne permet pas d'identifier la cible d'écriture prévue.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p11-f02.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p11-f02.webp" alt="Sélectionnez la cible lorsque plusieurs périphériques sont connectés" width="894" height="675" style="width:100%;max-width:894px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 15 : Sélectionnez la cible lorsque plusieurs appareils sont connectés</strong></figcaption>
</figure>

### 5. Mise à jour complète de update.img {#5-complete-updateimg-upgrade}

Sélectionnez update.img, connectez-vous dans Maskrom/Loader et cliquez sur Mise à jour. V1.2 dit que cette interface accepte également les fichiers Loader. Vérifiez la disponibilité des fichiers, format/corruption, digest, version packer, taille de partition, drapeau de puce et communication. Inspecter les câbles pour les défaillances intermittentes et le côté du dispositif pour les défaillances répétables.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p07-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p07-f01.webp" alt="Sélectionnez update.img, validez le mode périphérique, puis démarrez la mise à jour" width="849" height="636" style="width:100%;max-width:849px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 16 : Sélectionner update.img, confirmer le mode de périphérique, puis commencer la mise à niveau</strong></figcaption>
</figure>

L'interface de mise à niveau 2018 V1.2 est présentée ci-dessous. Cette édition accepte également un fichier Loader via Firmware; confirmez si l'opération envisagée utilise un update.img complet ou seulement Loader.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p07-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p07-f01.webp" alt="Contrôles de sélection et de mise à niveau des micrologiciels dans V1.2" width="796" height="633" style="width:100%;max-width:796px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 17: Contrôles de sélection et de mise à niveau des logiciels dans V1.2</strong></figcaption>
</figure>

### 6. Forcer l'écriture par adresse {#6-force-writing-by-address}

Activer Force écrire par adresse, choisir le fichier, entrer l'adresse et sélectionner l'entrée à exécuter. Ceci contourne l'adressage normal de la partition ; vérifier la mise en page réelle, plutôt que de l'utiliser pour contourner une image incorrecte ou surdimensionnée.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p08-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p08-f01.webp" alt="Pour l'adresse forcée écrit, vérifiez le fichier, l'adresse et l'entrée sélectionnée" width="894" height="671" style="width:100%;max-width:894px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 18 : Pour l'adresse forcée, vérifiez le fichier, l'adresse et l'entrée sélectionnée</strong></figcaption>
</figure>

### 7. Stockage de l'effacement {#7-erase-storage}

Le manuel 2021 nécessite Maskrom et un téléchargement Boot réussi avant l'effacement. Les listes d'effacement secteur seulement eMMC; les listes d'effacement complet `emmc|nor|nand`. Le manuel 2018 dit Effacer Flash couvre tous les blocs, y compris les blocs système précédant le firmware. Il peut précéder une réessayer après des échecs de mise à niveau répétés, mais détruit les données. Ne présumez pas que le support SPI-effacement en ligne de commande plus récent existe dans cette ancienne interface graphique.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p09-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p09-f01.webp" alt="Effacer et effacer complètement les secteurs utilisent différents contrôles" width="894" height="677" style="width:100%;max-width:894px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 19: Effacer et effacer complètement les secteurs utilisent différents contrôles</strong></figcaption>
</figure>

### 8. Lire l'information sur la puce {#8-read-chip-information}

Lire l'information de puce; `Image Chip Flag` doit correspondre au drapeau utilisé lors de l'emballage du chargeur/du logiciel de confirmation. Sur l'inadéquation préparer les fichiers de puces appropriés.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p09-f02.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p09-f02.webp" alt="Vérifiez le drapeau de la puce d'image dans la sortie de la puce de lecture" width="849" height="403" style="width:100%;max-width:849px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 20 : Vérifiez le drapeau de la puce d'image dans la sortie de la puce de lecture</strong></figcaption>
</figure>

La zone de sortie V1.2 affiche également le drapeau de la puce. Pour une défaillance de contrôle de puce, comparez cette valeur avec la configuration du firmware ou du chargeur.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p12-f02.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p12-f02.webp" alt="Informations sur les puces et sortie de la puce d'image dans V1.2" width="834" height="382" style="width:100%;max-width:834px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 21: Informations sur les puces et sortie de la puce d'image dans V1.2</strong></figcaption>
</figure>

L'exemple d'emballage source ci-dessous met en évidence le champ de puces. Il illustre la correspondance entre le drapeau emballé et la lecture; ne copiez pas la valeur de puce représentée à une autre carte.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p12-f03.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p12-f03.webp" alt="Exemple de champ de puce dans la configuration de l'emballage" width="836" height="161" style="width:100%;max-width:836px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 22: Exemple de champ de puce dans la configuration de l'emballage</strong></figcaption>
</figure>

### 9. Types de stockage multiples {#9-multiple-storage-types}

Télécharger Boot in Maskrom et lire la liste de stockage : un contrôle marque le stockage courant, une croix signifie non supportée, et un cercle signifie supporté. Sélectionnez une entrée en cercle et changez de stockage.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p10-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p10-f01.webp" alt="Lire la liste de stockage et passer à une cible prise en charge" width="849" height="634" style="width:100%;max-width:849px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 23 : Lire la liste de stockage et passer à une cible prise en charge</strong></figcaption>
</figure>

### 10. Dépaqueter le firmware {#10-unpack-firmware}

Le déballage utilise `output`: `boot.bin` est le chargeur emballé, `firmware.img` est le firmware interne afptool, et `Android` contient le firmware.img élargi. Les noms de fichiers source sont conservés.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p11-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p11-f01.webp" alt="Utiliser Unpack pour extraire des images du firmware sélectionné" width="894" height="675" style="width:100%;max-width:894px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 24: Utiliser un pack pour extraire des images du firmware sélectionné</strong></figcaption>
</figure>

Dans V1.2, Unpack est dans la fonction avancée. Sa sortie est pour inspecter le contenu du firmware; le déballage ne clignote pas automatiquement un périphérique.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p08-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p08-f01.webp" alt="Déballage de micrologiciels dans la fonction avancée V1.2" width="780" height="246" style="width:100%;max-width:780px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 25: Déballage des logiciels firmware dans la fonction avancée V1.2</strong></figcaption>
</figure>

### 11. GPT et capacités {#11-gpt-and-capabilities}

V1.2 accepte les paramètres ou `partition_table.img` pour GPT. Lors de l'utilisation du paramètre, vérifiez d'abord qu'il contient `TYPE:GPT`.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p09-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p09-f01.webp" alt="TYPE:GPT dans le paramètre" width="801" height="288" style="width:100%;max-width:801px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 26: TYPE:GPT dans le paramètre</strong></figcaption>
</figure>

La dernière partition nécessite la propriété `grow` pour recevoir l'espace de stockage restant. Conserver les adresses et noms du projet plutôt que de copier la mise en page de l'exemple.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p09-f02.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p09-f02.webp" alt="La propriété de croissance sur la dernière partition" width="835" height="118" style="width:100%;max-width:835px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 27 : La propriété de croissance sur la dernière partition</strong></figcaption>
</figure>

Après avoir vérifié la description de partition, sélectionnez le paramètre correspondant ou l'image GPT dans la zone de téléchargement. La figure montre la sélection V1.2.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p09-f03.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p09-f03.webp" alt="Sélectionnez le fichier de partition-description GPT dans la zone de téléchargement" width="784" height="535" style="width:100%;max-width:784px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 28: Sélectionnez le fichier de partition-description GPT dans la zone de téléchargement</strong></figcaption>
</figure>

Avant de télécharger, inspecter `Read Capability`. `DirectLBA` doit être activé; sinon l'outil signale GPT comme non supporté. La force d'écrire par adresse ne supprime pas cette exigence.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p10-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p10-f01.webp" alt="Capacité DirectLBA dans la sortie Read Capacity" width="835" height="469" style="width:100%;max-width:835px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 29: Capacité directe de l'ALB dans la sortie de la capacité de lecture</strong></figcaption>
</figure>

### 12. Le Conseil de sécurité Effacer les numéros de série et le dépannage {#12-clear-serial-numbers-and-troubleshoot}

#### 12.1 Effacer les numéros de série {#121-clear-serial-numbers}

V1.2 Effacer sn supprime les numéros de série écrits par l'outil de bibliothèque unifiée. Le manuel anglais identifie également la SN/MAC dans le secteur IDBlock3; détermine les informations relatives aux dispositifs qui doivent être effacées.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p11-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p11-f01.webp" alt="Effacer le sn dans V1.2" width="787" height="546" style="width:100%;max-width:787px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 30: Effacer le sn dans la section V1.2</strong></figcaption>
</figure>

#### 12.2 Pièce manquante {#122-missing-download-item}

Pour un élément de téléchargement manquant, vérifiez le chemin d'image de la partition nommée. L'exemple chinois nomme le noyau; l'exemple anglais signale un fichier de démarrage manquant. Suivez le message d'erreur réel pour localiser le fichier.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p11-f02.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p11-f02.webp" alt="Élément de téléchargement manquant : inspectez le fichier nommé dans le message" width="459" height="230" style="width:100%;max-width:459px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 31: Élément de téléchargement manquant: Inspecter le fichier nommé dans le message</strong></figcaption>
</figure>

#### 12.3 Défaillance du chargement du firmware {#123-firmware-loading-failure}

Vérifiez si un autre programme détient le fichier firmware, si son format est correct et s'il est endommagé. Pour vérifier la défaillance de la puce, retourner à Lire les informations de la puce et comparer `Image Chip Flag` avec le drapeau d'emballage Loader/firmware.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p12-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p12-f01.webp" alt="Message de défaillance du chargement du firmware" width="390" height="236" style="width:100%;max-width:390px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 32: Message de défaillance du chargement du micrologiciel</strong></figcaption>
</figure>

#### 12.4 Défaut de téléchargement ou de vérification {#124-download-or-verification-failure}

- **Filt de téléchargement de la boîte**: vérifier la compatibilité de la soudure DDR, SoC et Loader, et USB; redémarrer avant de réessayer.
- **Filt de téléchargement de logiciels ou de partition**: le manuel chinois recommande de mettre à jour Rockusb et l'outil; l'édition anglaise appelle également l'outil et Loader. Essayez un câble blindé et un port PC arrière, et inspectez le support flash, le soudage et les dommages.
- **Echec de vérification**: confirmez que les partitions de paramètres peuvent contenir leurs images, puis vérifiez la cartographie flash et la stabilité DDR. La source suggère d'effacer avant de réessayer au besoin, ce qui nécessite d'évaluer la perte de données d'abord.

#### 12.5 L'écriture GPT n'est pas prise en charge {#125-gpt-writing-not-supported}

Pour le message ci-dessous, utilisez `Read Capability` pour confirmer que `DirectLBA` est activé, puis vérifiez la configuration GPT du projet.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p13-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p13-f01.webp" alt="Vérifiez DirectLBA lorsque GPT n'est pas pris en charge" width="834" height="174" style="width:100%;max-width:834px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 33: Vérifiez DirectLBA lorsque le TPG n'est pas pris en charge</strong></figcaption>
</figure>

#### 12.6 Chemins, autorisations et modifications de configuration {#126-paths-permissions-and-configuration-changes}

Utilisez un chemin d'outils en anglais uniquement sur les systèmes non chinois. L'édition chinoise donne un nom spécifique à Windows 7/Vista. Redémarrer l'outil après avoir changé `Config.ini`.

### Différences supplémentaires entre le chinois et l'anglais {#additional-chineseenglish-v12-differences}

Instructions d'effacement en anglais d'abord sélectionnez update.img ou loader.bin avec Firmware, connectez-vous dans Maskrom/Loader et cliquez sur EffacerFlash; le manuel chinois 2021 nécessite explicitement Maskrom et un téléchargement de boot précédent. Suivez la version actuelle. English Clear sn spécifie SN/MAC dans le secteur IDBlock3, tandis que le chinois décrit les numéros de série de l'outil de bibliothèque unifiée. Conseils de téléchargement-défailure en anglais met à jour l'outil et Loader; chinois met à jour Rockusb et l'outil, alors vérifiez les deux. L'anglais nécessite un compte administrateur; le chinois désigne spécifiquement Win7/Vista.

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Répertoire des outils GitHub, versions et SHA-256 {#github-tool-directory-versions-and-sha-256}

Ouvrez le répertoire GitHub correspondant, sélectionnez l'hôte/version requis, puis vérifiez le hash du fichier et extraire le répertoire complet. Liens ci-dessous les répertoires de dépôt ouverts.

[Ouvrir le répertoire des outils sur GitHub](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/rkdevtool)

| Plateforme / version | Fichier | SHA-256 |
|---|---|---|
| Windows / 3.37 notes de sortie | `RKDevTool-windows-directory-snapshot.zip` | `d453bd22c00141f12ef39469629d478aa61304763bdb2977288d6f019a74f20c` |

[GitHub · catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json) · [SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## Documents et chiffres de sources {#source-documents-and-figures}

- RKDevTool_manual_v1.2_cn.pdf
- RKDevTool_manual_v1.2_en.pdf
- 开发工具使用说明_v1.0.pdf


## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [Guide d'application de stockage de puces de roche: Flash, flux de démarrage, partitions, programmation et stockage des fournisseurs](/fr/articles/099-rockchip-storage-application/)
- [DriverAssistant 5.13: installer les pilotes Rockusb et ADB sur Windows](/fr/articles/rockchip-tool-driver-assistant/)
- [upgrade_tool téléchargement: ligne de commande Rockchip firmware workflow](/fr/articles/rockchip-tool-upgrade-tool/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
