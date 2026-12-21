---
title: 'Analyse de la défaillance du firmware Rockchip: Code de démarrage, IDB, NAND et EMMC'
description: 'Analyse des défaillances du firmware Rockchip: code de démarrage, IDB, NAND et EMMC — V1.2'
excerpt: 'Analyse de la défaillance du firmware Rockchip: Code de démarrage, IDB, NAND et EMMC'
translation_key: 253-rockchip-firmware-upgrade-failure-analysis
slug: 253-rockchip-firmware-upgrade-failure-analysis
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- ArmSoM
- Rockchip
- firmware
- NAND
- EMMC
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Analyse de la défaillance du firmware Rockchip: Code de démarrage, IDB, NAND et EMMC

Référence de la plateforme ArmSomM : contenu technique complet du fabricant RK Firmware Upgrade Function Analysis 1.2. La seule source est un PDF chinois de 25 pages; l'anglais, le russe et l'allemand sont des traductions complètes et les quatre utilisent 45 chiffres originaux. Les journaux d'outils, les comparaisons binaires, les données sur les PCB et les formes d'onde demeurent dans les captures d'écran originales; les caractères peu clairs ne sont pas devinés. Le code de lot lisible et la table de puissance finale sont également transcrits. Les exemples couvrent plusieurs anciens SoCs/outils, pas testés ArmSoM boards. Vérifier le matériel réel, BSP, la feuille de données mémoire et la chaîne de démarrage.

## Contrôles de portée et de source {#scope-and-source-checks}

- Il s'agit de dépanner les heuristiques des fournisseurs, et non de prouver qu'un seul message identifie un composant défaillant. Préserver les registres, vérifier le firmware/puissance, puis inspecter les preuves. Le retravail et le remplacement des puces nécessitent des installations qualifiées.
- Réparation, effacement, reflashing et écritures divers peuvent détruire les données ou l'état de démarrage. Sauvegarder et vérifier les tailles exactes des cibles/partition. Les périphériques de démarrage sécurisés ont besoin d'un firmware signé assorti, non pas de contourner la vérification.
- Les pull-ups Pin38-à-VCC,10K et EXT CSD179/167/162 s'appliquent uniquement aux pièces/platesformes correspondantes. Les orthographes sources RTS_n, DATO et RK3329 sont explicitement marqués; jamais ne permet de déduire le câblage ou l'identité SoC d'une typo probable.
- Les tableaux d'ID FLASH couvrent les valeurs historiques communes, pas toutes les pièces modernes. Le séparateur de fuite après D3 n'identifie pas une deuxième valeur; aucun n'est inventé. Interpréter00/FF uniquement dans le contexte du diagnostic source, et non comme substitut aux essais électriques.
- Page25 est une table de puissance uniquement image, conservée et transcrite ligne par ligne : Ta=25°C à 3.3V, VCC2.7V–3.6V et une ondulation de pointe à pointe de 60mV. Les gammes body100-300mA/100-700uA ne sont pas des garanties identiques à cet exemple monomodèle.
- La troisième capture d'écran de code par lots à la page17 est déjà coupée à droite dans le PDF. Sa commande complète peut être récupérée à partir de la capture d'écran précédente et du changement explicite-RK29→-RK30 ; les deux originaux restent. Les dates/temps dans les journaux demeurent le contexte technique; les dates de couverture, le tableau de contact et de révision sont supprimés. Aucun flash, effacement, changement de registre ou opération matérielle n'a été effectué.

## 1. Aperçu général {#1-overview}

Les usines et les ingénieurs rencontrent fréquemment des défaillances de firmware-upgrade. Ce guide recueille des problèmes communs et des suggestions diagnostiques. Les outils continuent d'évoluer, de sorte que les messages exacts peuvent différer, tandis que les messages pour le même type de défaillance devraient être semblables.

## 2. Défauts courants et analyse {#2-common-failures-and-analysis}

### 2.1. Défaut de téléchargement du code de démarrage {#21-boot-code-download-failure}

Message dans l'outil de production:

![Capture d'écran ou diagramme original, PDF page 2, figure 1](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p002-figure-01.webp)

Message dans l'outil de développement:

![Capture d'écran ou diagramme original, PDF page 2, figure 2](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p002-figure-02.webp)

Fichier de connexion dans le répertoire de l'outil de production :

![Capture d'écran ou diagramme original, PDF page 3, figure 3](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p003-figure-01.webp)

Fichier de connexion dans le répertoire de l'outil de développement :

![Capture d'écran ou diagramme original, PDF page 3, figure 4](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p003-figure-02.webp)

Causes possibles:

1. Mauvaise qualité du signal USB.

2. Mauvaises articulations de soudure SoC ou problèmes de puissance.

3. Problèmes liés au DDR.

4. Alimentation insuffisante.

5. Un firmware non signé utilisé sur un périphérique sécurisé.

Étapes du diagnostic :

1. Utilisez l'outil de test de DDR pour vérifier les problèmes de soudure-joint.

2. Utilisez un câble USB 2.0 de bonne qualité et court connecté à un port USB PC arrière pour la mise à niveau.

3. Vérifier si les composants ESD USB sont présents et correctement spécifiés.

4. Vérifiez la tension d'alimentation USB et l'ondulation.

5. Vérifiez si les traces USB sont parallèles à d'autres traces sur les couches adjacentes.

6. Vérifiez les valeurs de résistance et de condensateur autour des circuits SoC et USB.

7. Utilisez l'alimentation ou la batterie externe supportée par le conseil.

8. Les périphériques de démarrage sécurisés nécessitent le firmware correctement signé correspondant.

### 2.2. Le test du périphérique échoue après le téléchargement réussi du code de démarrage {#22-device-test-fails-after-successful-boot-code-download}

Message de l'outil de production:

![Capture d'écran ou diagramme original, PDF page 4, figure 5](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p004-figure-01.webp)

Message d'outil de développement:

![Capture d'écran ou diagramme original, PDF page 4, figure 6](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p004-figure-02.webp)

Registre des outils de production:

![Capture d'écran ou diagramme original, PDF page 5, figure 7](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p005-figure-01.webp)

Registre des outils de développement :

![Capture d'écran ou diagramme original, PDF page 5, figure 8](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p005-figure-02.webp)

Causes possibles:

1. Les composants de DDR ou le routage des BPC de DDR; la source considère ces éléments relativement probables.

2. Mauvaise qualité du signal USB.

3. Mauvais usbplug utilisé pour l'emballage minichargeur sous U-Boot.

Étapes du diagnostic :

1. Tester la soudure DDR avec l'outil de test DDR.

2. Examiner l'acheminement des PCB des DDR pour les infractions aux règles de mise en page.

3. Remplacer le composant de DDR si le diagnostic le justifie.

4. Pour les vérifications USB, suivez la section 2.1.

5. Connectez la console série et déterminez si le processeur atteint l'initialisation DDR ou USBplug.

### 2.3. Préparation de la BID: problèmes de soudure NAND FLASH ou EMMC {#23-idb-preparation-nand-flash-or-emmc-soldering-problems}

Rapports sur les outils de production Défaut de préparation de la BID :

![Capture d'écran ou diagramme original, PDF page 6, figure 9](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p006-figure-01.webp)

Registre des outils de production:

![Capture d'écran ou diagramme original, PDF page 6, figure 10](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p006-figure-02.webp)

L'outil de développement signale une erreur d'écriture de ID_BLOCK :

![Capture d'écran ou diagramme original, PDF page 7, figure 11](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p007-figure-01.webp)

Le journal de l'outil de développement indique que NAND FLASH n'a pas été trouvé et que l'écriture de ID_BLOCK a échoué.

Causes possibles:

1. Mauvaises articulations de soudure NAND FLASH/EMMC.

2. Non soutenu NAND FLASH.

3. Défauts de PCB.

4. Fourniture incorrecte de FLASH VCCQ.

5. Sélection incorrecte de la SEL FLASH à l'AP.

6. Il manque des CMD et des D0 pour EMMC.

Étapes du diagnostic :

1. Retravailler la soudure NAND FLASH/EMMC et inspecter le PCB en utilisant des procédures de réparation de cartes qualifiées.

2. Comparer schéma et fiche technique NAND, en particulier la broche 38. La source dit que la plupart des pièces Toshiba, Sandisk et Samsung nécessitent VCC là, sans aucune exigence pour d'autres pièces. Il s'agit d'une généralisation historique : la fiche technique et le paquetage de la partie exacte font autorité.

3. Pour les NAND non soutenus, obtenir une mise à jour appropriée du pilote par le canal de soutien du fournisseur et inspecter sa liste de soutien NAND pour confirmer la partie réelle.

4. Utilisez des journaux de série pour diagnostiquer la soudure. Un appareil normal NAND imprime les ID FLASH comme ci-dessous. Un appareil EMMC n'affiche normalement pas les ID FLASH dans le chemin de démarrage de cette source.

![Capture d'écran ou diagramme original, PDF page 8, figure 12](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p008-figure-01.webp)

Le premier octet d'identification FLASH identifie le fabricant:

| ID | Fabricant |
| --- | --- |
| 2C | Micron |
| AD | Hynix |
| 45 | Sandisk |
| 89 | Intel |
| EC | Samsung |
| 98 | Toshiba |
| 00 | Pas de connexion avec NAND FLASH |
| FF | Pas de connexion avec NAND FLASH |
| Autres valeurs | Mauvaise soudure ou non soutenue NAND FLASH. |

Le deuxième octet indique la capacité; les valeurs de source communes suivent:

| ID | Capacité |
| --- | --- |
| 75 | 32MB |
| 76 | 64MB |
| 78、79、F1、D1 | 128MB |
| D.71 | 256MB |
| DC | 512MB |
| D3、 | 1GB |
| D5、48 | 2GB |
| D7、68 | 4GB |
| D9-88-DE3A64 | 8GB |
| 3C、A8、84 | 16GB |
| Autres valeurs | Mauvaise soudure ou non soutenue NAND FLASH. |

Exemples de diagnostics:

1. La log ci-dessous est attribuée par la source à la mauvaise soudure de NAND FLASH ou EMMC.

![Capture d'écran ou diagramme original, PDF page 9, figure 13](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p009-figure-01.webp)

2. Seulement deux puces NAND sont installées, mais le système en détecte quatre. La source attribue cette caractéristique à la soudure de la puce de sélection de NAND (CS) défectueuse.

![Capture d'écran ou diagramme original, PDF page 10, figure 14](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p010-figure-01.webp)

3. Deux puces NAND sont installées et détectées, mais leurs identifiants sont erronés. Le premier octet 2c identifie Micron. Le deuxième octet est de 8C au lieu du 88 attendu pour cet exemple; la source conclut à une défaillance de soudure. Ne traitez pas chaque ID non inscrit comme défectueux sans vérifier la partie exacte.

![Capture d'écran ou diagramme original, PDF page 10, figure 15](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p010-figure-02.webp)

### 2.4. Défaut d'écriture de la BID {#24-idb-writing-failure}

Rapports d'outils de production ID_BLOCK échec d'écriture:

![Capture d'écran ou diagramme original, PDF page 11, figure 16](/assets/localized/figures/en/6b83396022819731c41d.webp)

Outil de développement ID_BLOCK échec d'écriture:

![Capture d'écran ou diagramme original, PDF page 11, figure 17](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p011-figure-02.webp)

Le journal des outils de développement signale un décalage entre les comparaisons :

![Capture d'écran ou diagramme original, PDF page 12, figure 18](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p012-figure-01.webp)

Registre des outils de production:

![Capture d'écran ou diagramme original, PDF page 12, figure 19](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p012-figure-02.webp)

Plusieurs fichiers binaires apparaissent également dans le répertoire LOG:

![Capture d'écran ou diagramme original, PDF page 12, figure 20](/assets/localized/figures/en/125b08234da50d649109.webp)

Utilisez un outil de comparaison binaire sur les fichiers avec le même préfixe et les suffixes --flash-- et -file--, par exemple:

![Capture d'écran ou diagramme original, PDF page 13, figure 21](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p013-figure-01.webp)

Dans l'exemple ci-dessous, un ou quelques bits différents suggèrent des problèmes de DDR. Suivez la section 2.2; c'est un indice diagnostique, pas une preuve en soi.

![Capture d'écran ou diagramme original, PDF page 13, figure 22](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p013-figure-02.webp)

De nombreux bits différents indiquent généralement des problèmes NAND dans les exemples de la source. Ça suggère de réessayer la mise à niveau. Des condensateurs de filtre à écoulement ou manquants peuvent causer le même symptôme. Si la puissance est normale et que les mises à niveau répétées ne la résolvent pas, remplacez NAND après avoir confirmé le diagnostic.

![Capture d'écran ou diagramme original, PDF page 13, figure 23](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p013-figure-03.webp)

### 2.5. Firmware téléchargement échec {#25-firmware-download-failure}

Rapports d'outils de production firmware échec de téléchargement:

![Capture d'écran ou diagramme original, PDF page 14, figure 24](/assets/localized/figures/en/57ce9b4014559971daeb.webp)

Journal de l'outil de production: `WriteLBA failed`, code d'erreur `(-3)`.

![Capture d'écran ou diagramme original, PDF page 14, figure 25](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p014-figure-02.webp)

Journal de l'outil de production: `ReadLBA failed`, code d'erreur `(-4)`.

![Capture d'écran ou diagramme original, PDF page 14, figure 26](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p014-figure-03.webp)

La source attribue les deux cas à la communication USB interrompue. Utilisez les vérifications de la section 2.1.

Log des outils de production: `RKA_File_Check failed`.

![Capture d'écran ou diagramme original, PDF page 15, figure 27](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p015-figure-01.webp)

Le répertoire de log contient également deux fichiers: les données firmware prévues et les données incorrectes lues à partir du flash.

![Capture d'écran ou diagramme original, PDF page 15, figure 28](/assets/localized/figures/en/53f5c7e24e52644f0eda.webp)

Comparez les deux fichiers. Un ou quelques bits différents suggèrent des problèmes de DDR; suivre la section 2.2.

![Capture d'écran ou diagramme original, PDF page 16, figure 29](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p016-figure-01.webp)

![Capture d'écran ou diagramme original, PDF page 16, figure 30](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p016-figure-02.webp)

Pour de nombreux bits différents, la source soupçonne NAND et propose le mode --Repair-- ou -Erase IDB-- dans l'outil de développement avant de reflasher. Ces opérations peuvent détruire les données et démarrer les métadonnées : sauvegarder et vérifier la cible d'abord. Les images de bouton d'origine sont conservées ci-dessous.

![Capture d'écran ou diagramme original, PDF page 16, figure 31](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p016-figure-03.webp)

Reflash seulement après l'étape de réparation/effacement sélectionnée et les vérifications nécessaires.

Des condensateurs de filtre à écoulement ou manquants peuvent aussi en être la cause. Si l'approvisionnement ne résout pas les vérifications et les réfractaires, remplacez NAND après diagnostic.

![Capture d'écran ou diagramme original, PDF page 16, figure 32](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p016-figure-04.webp)

Les messages/logs d'outils de développement sont semblables à l'outil de production, donc appliquer la même analyse.

### 2.6. Défaut de vérification de la puce {#26-chip-verification-failure}

La vérification de puces de l'outil de production échoue généralement lorsque le firmware sélectionné ne correspond pas au SoC. Pendant le développement, le paramètre puce utilisé pour le firmware de paquet peut être erroné. La source dit que l'outil de développement ne vérifie pas les informations de puce; le firmware erroné peut échouer à démarrer ou revenir en mode de mise à niveau. Reflashez le firmware correct.

![Capture d'écran ou diagramme original, PDF page 17, figure 33](/assets/localized/figures/en/4bb112bb7a31b1d3da6f.webp)

L'exemple firmware est pour RK30 mais a été mal emballé sous la forme de RK29. Ouvrez `mkupdate.bat` et corrigez le paramètre puce.

![Capture d'écran ou diagramme original, PDF page 17, figure 34](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p017-figure-02.webp)

```bat
Afptool -pack ./ Image\update.img
RKImageMaker.exe -RK29 RK30xxLoader(L)_V1.20.bin Image\update.img update.img -os_type:androidos
rem update.img is new format, Image\update.img is old format, so delete older format
del Image\update.img
pause
```

Changez l'argument de puce `RKImageMaker.exe` en `-RK30` pour cet exemple RK30.

![Capture d'écran ou diagramme original, PDF page 17, figure 35](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p017-figure-03.webp)

```bat
Afptool -pack ./ Image\update.img
RKImageMaker.exe -RK30 RK30xxLoader(L)_V1.20.bin Image\update.img update.img -os_type:androidos
rem update.img is new format, Image\update.img is old format, so delete older format
del Image\update.img
pause
```

Pour plus de détails sur la configuration, consultez les documents du répertoire des outils de génération de firmware.

## 3. Autres problèmes {#3-other-problems}

### 3.1. Toujours en mode de mise à jour après le redémarrage automatique {#31-still-in-upgrade-mode-after-automatic-reboot}

Cas 1: Après avoir clignoté avec l'outil de développement, le périphérique ne démarre pas et apparaît en mode mise à jour sur USB. La sortie série est présentée ci-dessous.

![Capture d'écran ou diagramme original, PDF page 18, figure 36](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p018-figure-01.webp)

État série de clés lisible (extrait; le journal complet reste dans l'image originale):

```text
unsigned!
SecureBootEn = 0
Boot ver: 2012-11-13#1.20
Error: Invaid tag(0x00000000)!
Load failed!
Begin recover...
GetRemapTbl flag = 1
Error: Invaid tag(0x00000000) in backup!
Start RockUsb...
2900305 UsbConnected
```

La source attribue cette case à la flashing misc.img sans clignoter recovery.img.

![Capture d'écran ou diagramme original, PDF page 19, figure 37](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p019-figure-01.webp)

Réparation: reflash recovery.img. La source décrit également l'écriture d'un autre fichier plus grand que 32KB pour divers pour effacer ses commandes ; ceci est destructeur et ne doit pas être appliqué aveuglément aux mises en page modernes.

Cas 2: la source énumère RK3329 et RK3368 comme exemples qui peuvent ne pas démarrer si trust.img n'a pas été clignoté. Flashez la trust.img correspondant. RK3329 est conservé tel qu'écrit et nécessite une vérification de la plateforme.

### 3.2. Les appareils EMMC ne démarrent pas à la mise en marche {#32-emmc-devices-do-not-boot-at-power-on}

La source associe cette dernière principalement avec RK3188, PX3, PX2, RK3066 et RK3168, après mise à jour du chargeur ou assemblage de la mémoire préprogrammée. Les vérifications suivent.

1. Inspecter le schéma/la mise en place. CMD et DATA0-DATA7 nécessitent des pull-ups; la source recommande 10K. Vérifiez leur soudure. Les traces EMMC ne doivent pas être acheminées par des connexions à des broches NC.

2. Mesurez le timing de la puissance avec un oscilloscope. La DMC devrait augmenter avec le VCCQ EMMC, comme indiqué. Certains appareils EMMC ne peuvent pas démarrer si la CMD monte après VCCQ.

![Capture d'écran ou diagramme original, PDF page 20, figure 38](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p020-figure-01.webp)

3. Vérifiez que les problèmes sont détectés. Certains appareils EMMC ne démarrent pas si des problèmes se produisent. La source a observé cela avec RK3066 plus un TI PMU et propose de changer la séquence de mise en marche.

![Capture d'écran ou diagramme original, PDF page 20, figure 39](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p020-figure-02.webp)

4. Vérifiez le dépassement sur CMD, CLK et DATA; la fin de série peut vous aider. Un fort sonnement CLK dans l'exemple peut causer des erreurs logiques.

![Capture d'écran ou diagramme original, PDF page 21, figure 40](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p021-figure-01.webp)

5. Vérifiez l'ondulation VCC; considérez les condensateurs de filtrage appropriés.

6. Pour la mémoire préprogrammée, vérifiez la configuration EXT CSD.

Paramètres de la source EXT CSD : octet 179 = 0x08 (démarrage à partir du boot1 sans ACK); octet 167 = 0x1F; octet 162 = 0x01 (remise à zéro). Laissez tous les autres paramètres aux valeurs par défaut. Il s'agit de valeurs sources spécifiques à la plate-forme, et non d'instructions de programmation universelles; certains paramètres peuvent être irréversibles.

Pour RK312X, RK3228, RK3366, RK3288 et RK3399, la source indique qu'après avoir clignoté, il y a généralement une ou plusieurs lignes EMMC D0-D7 mal connectées.

### 3.3. Le périphérique EMMC ne démarre pas après la réinitialisation {#33-emmc-device-fails-to-boot-after-reset}

Vérifiez que le EMMC_PWEN de SoC se connecte à la broche EMMC appelée RTS_n dans la source. Vérifier le nom du signal de schéma et de feuille de données; ne pas déduire une connexion à partir de cette étiquette potentiellement mal orthographiée.

Pour les firmwares préprogrammés sur RK3188, PX3, PX2, RK3066 ou RK3168, la source nécessite un octet EXTCSD 162 = 0x01.

### 3.4. Long délai avant LOADER sur EMMC {#34-long-delay-before-loader-on-emmc}

La source attribue le délai à BOOTROM entrant dans la détection NAND, ce qui prend plusieurs secondes. Les vérifications suivent.

1. Inspecter les plans et la mise en place, les roulages CMD et DATA0-DATA7 (recommandé 10K) et les joints de soudure. Ne pas diriger les signaux EMMC vers des broches NC. L'exemple PCB relie DATA6 à travers une broche NC et par conséquent des bottes lentement.

![Capture d'écran ou diagramme original, PDF page 22, figure 41](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p022-figure-01.webp)

2. Mesurez DATA0-DATA7 sur la mise en marche (la source épele le premier signal DATO). Le temps de montée des données doit être inférieur à 2us dans cet exemple. La figure 2 élargit la région rouge-ellipse de la figure 1 pour mesurer le temps de montée.

Graphique 1:

![Capture d'écran ou diagramme original, PDF page 23, figure 42](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p023-figure-01.webp)

Figure 2: forme d'onde étendue en période de montée.

![Capture d'écran ou diagramme original, PDF page 23, figure 43](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p023-figure-02.webp)

### 3.5. Erreurs de lecture/écriture d'EMMC pendant l'exécution d'Android {#35-emmc-readwrite-errors-while-android-runs}

Causes possibles:

1. L'alimentation en VCC/VCCQ est insuffisante et cause un effondrement de tension pendant le fonctionnement.

2. Mauvais routage et interférence grave.

Recours :

1. Vérifiez si l'activité externe telle que le Wi-Fi perturbe l'alimentation EMMC; la source recommande une alimentation séparée.
2. Mesurer le temps de l'autobus avec un oscilloscope. L'exemple montre un temps de maintien insuffisant au bord CLK en mode DDR, ce qui peut causer des erreurs logiques.

![Capture d'écran ou diagramme original, PDF page 24, figure 44](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p024-figure-01.webp)

### 3.6. Consommation d'énergie EMMC {#36-emmc-power-consumption}

La source cite 100-300mA en lecture/écriture et 100-700uA en attente. La consommation dépend du mode de vitesse, de la fréquence/capacité EMMC, de la tension d'interface, de la température, du processus du fabricant et de la résistance au traction. Ce qui suit est un exemple typique d'un modèle EMMC non spécifié, et non une limite universelle.

![Capture d'écran ou diagramme original, PDF page 25, figure 45](/docs/rockchip-firmware-upgrade-failure-analysis/assets/cn-p025-figure-01.webp)

TA=25°C @3.3V

| Mode | Valeur maximale/typique | Unité |
| --- | --- | --- |
| Sommeil automatique | 350 | uA |
| Sommeil (CMD5) | 200 maximum;130 typique | uA |
| Lire : vitesse par défaut | 100 | mA |
| Lire: haute vitesse | 200 | mA |
| Écrire : vitesse par défaut | 100 | mA |
| Écrire: haute vitesse | 200 | mA |

VCC:2.7V–3.6V; crête à crête maximale de 60mV.

[Rockchip](https://www.rock-chips.com/) · [ArmSoM](https://docs.armsom.org/)

{% endraw %}
