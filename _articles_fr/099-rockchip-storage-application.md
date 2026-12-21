---
title: 'Guide d''application de stockage de puces de roche: Flash, flux de démarrage, partitions, programmation et stockage des fournisseurs'
description: 'Guide d''application de stockage de puces de roche: Flash, flux de démarrage, partitions, programmation et stockage des fournisseurs — RK-SM-YF-017, V2.2.0; BOOTROM, FTL, MTD, GPT.'
translation_key: 099-rockchip-storage-application
slug: 099-rockchip-storage-application
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- Flash
- NAND
- EMMC
- Stockage des fournisseurs
- RK3588
excerpt: 'Guide d''application de stockage de puces de roche: Flash, flux de démarrage, partitions, programmation et stockage des fournisseurs — RK-SM-YF-017, V2.2.0; BOOTROM, FTL, MTD, GPT.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide d'application de stockage de puces de roche: Flash, flux de démarrage, partitions, programmation et stockage des fournisseurs

Le point de référence commun est le corps technique complet de RK-SM-YF-017 Chinese V2.2.0, vérifié chapitre par chapitre en regard de la source anglaise avec du matériel anglais seulement ajouté. La couverture anglaise indique V2.5.0, mais sa table de révision s'arrête à V2.2.0; la couverture n'établit pas que tout le contenu technique est plus récent. Le chinois utilise des chiffres originaux chinois; l'anglais, le russe et l'allemand utilisent des chiffres originaux anglais. Les chiffres supplémentaires en anglais seulement sont explicitement attribués dans toutes les langues. La source liste -tous les produits - sans version du noyau ; cela n'établit pas le support de chaque panneau ArmSoM. Il s'agit d'une référence de plate-forme: vérifier le SoC, contrôleur de stockage et périphérique, SDK/BSP, BOOTROM, Loader, U-Boot, noyau et partition. Aucune validation matérielle ArmSoM n'a été effectuée. Les descriptions et les prix des tests de fournisseurs sont des informations de source et des exemples historiques, et non des mesures ArmSoM, des devis courants ou des engagements en matière d'approvisionnement.

> Sécurité: effacement, programmation, effus/OTP, repartitionnement et écritures de l'ID du fournisseur peuvent entraîner une perte de données ou des changements irréversibles. L'exemple écrit ID 1 (SN); ne pas l'exécuter sur les appareils de production. Sauvegarder l'identité du périphérique et le firmware d'abord. Cette page n'exécute aucune commande.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerneau Linux de Rockchip](https://github.com/rockchip-linux/kernel) · [NOTES EDITORIELS](/docs/rockchip-storage-application/EDITORIAL-NOTES.md)

Références sources supplémentaires (partitions, U-Boot, Fournisseurs de stockage, programmation de production, flash open-source et double stockage, respectivement) :

- `Rockchip_Introduction_Partition`
- `Rockchip-Developer-Guide-UBoot-nextdev-CN`
- `RK Vendor Storage Application Note`
- `Rockchip量产烧录指南_v1.2`
- `Rockchip_Developer_Guide_Linux_Flash_Open_Source_Solution_CN`
- `Rockchip_Developer_Guide_Dual_Storage_CN`

<!-- Chinese baseline PDF p.5 -->

## Différences de source et traitement {#source-differences-and-treatment}

Les tableaux ci-dessous suivent systématiquement le niveau de référence approuvé pour le V2.2.0 chinois. Les valeurs contradictoires ne sont pas remplacées silencieusement par des valeurs anglaises :

- §2.3: Les paquets SPI NOR sont classés `5x4 SOP8/8x6 WSON`; la page 9 en anglais ne contient que `5x4 SOP8`. L'entrée chinoise est conservée.
- §2.8: La page 17 de la version anglaise spécifie SLC NAND / Nand V6 ECC comme `16 bits per 1KB`; la table chinoise dit `16bits ECC`, tandis que sa prose §3.1 dit séparément `16bits/1KB`. Cette clarification anglaise est conservée ici sans réécrire la table source.
- §4.1: La page 23 chinoise donne RK2108 SD Boot sous `N`, contre `Y` en anglais. La Chine donne RK3328 et RK3399 EMMC/NAND Boot sous `Y/N`, tandis que l'anglais donne `N/Y` pour les deux. RK3399 SPI NAND est `Y*1` en chinois et `Y` en anglais. La ligne chinoise nommée `RK3229` correspond à `RK3228` en anglais. Ces conflits de sources nécessitent une vérification; ni la table ne certifie le support du démarrage du tableau.
- §4.2: La page 26 de l'anglais qualifie également la cellule RK3568/RK3566 USB1 de `3.0 OTG (RK3568 Only)`; la page 25 de chinois dit seulement `3.0 OTG`. Conserver la restriction anglaise pour les contrôles d'adaptation plutôt que de déduire la capacité générale RK3566.
- §4.3: Les deux tables source d'ordre de démarrage contiennent `EMMC--`; ceci est conservé en attendant la clarification. Les ruptures de diagramme proviennent de la pagination PDF; les deux parties sont conservées sans redessiner ou deviner les connexions.
- §7.2: Le chemin de table `drivers/rkand` est en conflit avec le `./drivers/rk_nand/` ultérieur. Les deux sont conservés. Les noms d'API `vendor_storage_read` et `rk_vendor_write`, ainsi que les chaînes de code telles que `% s` et `% x`, sont également conservés; les exemples ne sont pas certifiés directement compilables ou sûrs à exécuter.
- §6.1.4-6.1.5: Les deux sources comparent l'outil Linux avec l'outil -Android; cela n'a pas été changé pour Windows. La formulation originale de l'appel -readback pour `RB_CHECK_OFF` et sa polarité de drapeau sont floues; ne pas déduire les valeurs de configuration de son nom.

## 1. Conventions relatives à la désignation {#1-naming-conventions}

| Nom | Descriptif |
| --- | --- |
| SPI Nand | NAND sur SPI, principalement SLC NAND |
| IPV non plus | NOR sur l'ISP |
| PP Nand | Périphériques parallèles NAND; NAND parallèles, SLC\MLC\TLC NAND |
| Flash | Terme collectif pour SPI NAND, SPI NOR et PP NAND |
| Nand | Terme collectif pour les dispositifs NAND, y compris SPI NAND et PP NAND |
| Octal SPI DTR Ni flash | Octal SPI NOR flash avec un échantillonnage à double taux de données |
| Flash OCTA | Flash SPI octal, y compris NAND SPI octal et NAND SPI octal |

<!-- Chinese baseline PDF p.6 -->

## 2. Introduction au flash {#2-introduction-to-flash}

### 2.1 Types de stockage Flash {#21-flash-storage-types}

Au sens large, le flash inclut tout stockage non volatil basé sur la technologie flash NAND et NOR flash, comme EMMC et SPI flash couramment utilisé dans les appareils RK, ainsi que PCIe SSD, SATA SSD et UFS qui sont devenus plus familiers ces dernières années. L'introduction suivante explique leurs différences. Un périphérique de stockage comprend principalement deux parties: le die de stockage et le contrôleur d'interface, communément appelé die et controller.

![2.1 Types de stockage Flash: source originale en anglais, page 7](/docs/rockchip-storage-application/assets/en-p007-figure-01.webp)

*2.1 Types de stockage Flash: source originale en anglais, page 7*

Le flash die en fin de compte stocke les données utilisateur, comme l'illustre le tableau Flash NAND dans la figure. Les fabricants produisent des matrices de différentes capacités et les combinent avec différents contrôleurs pour former des dispositifs de stockage pour différentes industries. Par exemple, un flash NAND avec une interface EMMC devient un appareil EMMC, et un flash NOR avec une interface SPI devient un périphérique flash SPI. Comme la puce RK, ces dispositifs de stockage fonctionnent généralement aussi firmware interne. Certaines implémentations de dispositifs de stockage sont décrites ci-dessous :

<!-- Chinese baseline PDF p.7 -->

| Appareil | Composition du périphérique | Contrôleur d'hôte | Logiciel spécial côté hôte |
| --- | --- | --- | --- |
| IPV non plus | Interface NOR + SPI | Contrôleur FSPI/SPI | Relativement simple : un système de fichiers avec nivellement d'usure et mises à jour hors-lieu est suffisant |
| PP Nand | NAND + interface parallèle | Contrôleur NandC | Algorithme ou système de fichiers FTL avec FTL |
| SPI Nand | Interface NAND + SPI | Contrôleur FSPI/SPI | Algorithme ou système de fichiers FTL avec FTL |
| eMMC | Interface NAND + EMMC + algorithme FTL | Contrôleur SDMMC/SDHCI | Cadre du protocole MMC |
| Carte SD | Interface NAND + SDIO + algorithme FTL | Contrôleur SDMMC | Cadre du protocole MMC |
| SATA SSD | Interface NAND + SATA + algorithme FTL | Contrôleur de sata | Cadre du protocole SATA |
| NVMe SSD | Interface NAND + PCIe + algorithme FTL | Contrôleur PCIe | Cadre du protocole NVMe |
| UFS | Interface NAND + UFS + algorithme FTL | Contrôleur UFS | Cadre du protocole UFS |
| ... |  |  |  |

Remarques :

- Les appareils Flash évoluent vers des contrôleurs d'interface plus rapides, un parallélisme interne plus grand et des capacités plus grandes.
- Outre les types de stockage courants ci-dessus, les produits RK ont également pris en charge le SD NAND dans des paquets de montage en surface.
- Tous les appareils basés sur le flash NAND nécessitent un algorithme FTL pour gérer NAND; les raisons sont expliquées dans - Principes de base de NAND.
- PP NAND et SPI NAND n'intègrent pas leur propre algorithme FTL, de sorte que le logiciel hôte doit fournir un algorithme FTL ou un système de fichiers qui en inclut un.

La figure suivante explique la relation entre les fabricants, les marques de stockage et les contrôleurs RK:

![2.1 Types de stockage Flash: source originale en anglais, page 9](/assets/localized/figures/en/12081e517cbda9f2f76f.webp)

*2.1 Types de stockage Flash: source originale en anglais, page 9*

> Ajout de source anglaise (page 9): dépendance de MLC/TLC NAND par rapport au coût de la zone de SOC de FTL, de NandC et du nombre de broches PP NAND a conduit RK à éliminer progressivement l'interface PP NAND; la source décrit donc ses produits flash actuels comme étant principalement le flash SPI. Il s'agit d'un fond de plateforme source, pas d'une revendication sur chaque produit ArmSoM actuel.

<!-- Chinese baseline PDF p.8 -->

### 2.2 Sélection du flash {#22-selecting-flash}

SLC NAND, SPI NAND et SPI NOR : utilisez la référence de sélection GigaDevice pour comprendre la gamme de composants flash. Voir le lien de référence de sélection des composants GD.

### 2.3 Brève comparaison des types de flash {#23-brief-comparison-of-flash-types}

Une simple comparaison de plusieurs types de stockage primaire RK:

| Type de stockage | Stabilité | Prix unitaire | Dimensions et colis communs | Taux d'entrée/sortie | Capacité commune |
| --- | --- | --- | --- | --- | --- |
| EMMC | Bonne | Élevé | 13x11.5 153 FBGA | DDR 200M (HS400) | >= 1GB |
| SLC Nand | Nornale | Nornale | 20x12 TSOP48 | 30 millions de DTS | 128MB~512MB |
| SPI Nand | Nornale | Faible | 8x6 WSON | 133M DTS 80M DDR | 64MB~512MB |
| IPV non plus | Bonne | Faible | 5x4 SOP8/8x6 WSON | 166M DTS 104M DDR | <= 128MB |
| SPI octal | Nornale | Élevé | 8x6 24-BALL TFBGA | 120 millions de DDR | 128MB~512MB |
| ICP octal non plus | Bonne | Élevé | 8x6 24-BALL TFBGA | 200 millions de DDR | <= 128MB |

Remarques :

- EMMC offre une grande capacité, une stabilité relativement élevée et des lectures/écritures rapides, mais coûte plus cher par appareil, utilise un paquet plus grand et a une plus grande initialisation des frais généraux, généralement des centaines de millisecondes.
- SPI NAND offre un petit paquet, un coût unitaire faible et une capacité supérieure à la valeur du flash NOR. Cependant, les exigences de l'ECC et de l'algorithme de gestion du stockage limitent sa performance de lecture/écriture et sa stabilité à un niveau généralement moyen.
- SPI NOR offre un petit paquet, une stabilité élevée, un faible coût unitaire et peu d'initialisation logicielle. Sa vitesse de chargement est particulièrement bonne pour les petits firmwares, mais le transfert continu est plus lent que EMMC, et le coût des appareils devient plus élevé à des capacités plus grandes.
- Comme le NAND MLC/TLC PP dépend de FTL, le contrôleur NandC occupe plus de surface de puces et a besoin de nombreuses broches, RK a progressivement éliminé les interfaces PP NAND au cours des dernières années. Le stockage de petite capacité signifie donc principalement flash SPI, et le NAND MLC/TLC PP est omis du tableau ci-dessus.
- Les prix sont par appareil seulement; le coût par MB diminue avec la capacité augmente.

### 2.4 Paquets flash communs {#24-common-flash-packages}

Comparaison de plusieurs paquets:

<!-- Chinese baseline PDF p.9 -->

![2.4 Paquets flash communs: source originale en anglais, page 10](/docs/rockchip-storage-application/assets/en-p010-figure-01.webp)

*2.4 Paquets flash communs: source originale en anglais, page 10*

![2.4 Paquets flash communs: source originale en anglais, page 11](/docs/rockchip-storage-application/assets/en-p011-figure-01.webp)

*2.4 Paquets flash communs: source originale en anglais, page 11*

Paquets flash SLC NAND / SPI communs:

<!-- Chinese baseline PDF p.10 -->

![2.4 Paquets flash communs: source originale en anglais, page 11](/assets/localized/figures/en/863be94ba17a71405814.webp)

*2.4 Paquets flash communs: source originale en anglais, page 11*

Présentation de l'emballage

<!-- Chinese baseline PDF p.11 -->

### 2.5 Prix flash {#25-flash-prices}

| Type de stockage | Capacité | Prix (USD) |
| --- | --- | --- |
| SPINAND | 1Gbits QPI Consommateur | 0.53 |
| SPINAND | 2Gbits QPI Consommateur | 0.75 |
| SPINAND | 4Gbits QPI Consommateur | 1.7 |
| NAND SPI (choix limité de composants pour le mode lecture continue) | Par rapport aux appareils de même capacité | Environ +30% |
| PP | 1Gbits QPI Consommateur | 0.6 |
| PP | 2Gbits QPI Consommateur | 1.7 |
| PP | 4Gbits QPI Consommateur | 3.8 |
| Pas plus | Consommateur de l'IPQ 32Mbits | 0.15 |
| Pas plus | 64Mbits QPI Consommateur | 0.19 |
| Pas plus | 128Mbits QPI Consommateur | 0.35 |
| Pas plus | 256Mbits QPI Consommateur | 1.0 |
| Pas plus | 512Mbits QPI Consommateur | 2.5 |
| Pas plus | 1Gbits QPI Consommateur | 5.5 |
| Pas plus | 2Gbits QPI Consommateur | 11.5 |
| Pas plus | 256Mbits OPI Automatique | 2.1 |
| Pas plus | 512Mbits OPI Automatique | 3.6 |

Remarques :

- Les prix ci-dessus sont des cours du marché de fabricants spécifiques et excluent toute marge pour la communication avec les clients.
- Ils illustrent principalement les différences de prix entre les types de stockage et la tendance à l'augmentation des prix avec une capacité dans le même type.

<!-- Chinese baseline PDF p.12 -->

### 2.6 Principes de base de la NAND {#26-basic-principles-of-nand}

Structure physique d'un tableau flash NAND, utilisant comme exemple une structure commune SLC NAND:

![2.6 Principes de base de la NAND: source originale en anglais, page 13](/docs/rockchip-storage-application/assets/en-p013-figure-01.webp)

*2.6 Principes de base de la NAND : source originale en anglais, page 13*

Remarques :

- La NAND SLC est constituée de plusieurs blocs flash, habituellement 1024, 2048 ou 4096; la figure montre les blocs 2048.
- Un bloc est la plus petite unité d'effacement. Les blocs SLC NAND sont généralement 128KB ou 256KB; effaçant les changements logiques 0 à 1.
- Un bloc contient habituellement 64 pages; certains appareils ont jusqu'à 128 pages.
- Une page est l'unité de programmation/lecture NAND de base. La taille de la page SLC NAND est généralement 2KB ou 4KB; la programmation change logiquement de 1 à 0.
- Les niveaux logiques 0 et 1 sont des niveaux de tension physique dans chaque cellule bit.

L'exemple suivant utilise la NAND SLC implémentée avec une porte flottante :

<!-- Chinese baseline PDF p.13 -->

![2.6 Principes de base de la NAND: source originale en anglais, page 14](/docs/rockchip-storage-application/assets/en-p014-figure-01.webp)

*2.6 Principes de base de NAND: source originale en anglais, page 14*

La porte flottante interne est où flash stocke en fait les données. Les tensions appliquées à la porte de commande et au substrat déterminent si la charge entre ou quitte la porte flottante. Un 0 ou 1 logique dépend de la question de savoir si la tension de charge enregistrée dépasse un seuil particulier Vth:

- La programmation NAND charge la porte flottante en appliquant une tension élevée à la porte de commande. Au-dessus de Vth, elle représente 0.
- Conservation des données : la charge entre dans la barrière flottante sous haute tension et reste sans effacement, mais le champ électrique entre la barrière et le substrat provoque une perte de charge progressive au fil du temps.
- Cycle P/E : à mesure que les cycles Programme/Erase augmentent, l'oxyde entre la porte flottante et l'âge du substrat, ce qui affecte la rétention de charge.
- NAND efface la barrière flottante en appliquant une tension de substrat élevée. En dessous de Vth, il représente 1.

Conception Wordline et Bitline : pour charger/décharger efficacement des milliers de cellules NAND, des circuits auxiliaires Bitline/Wordline sont utilisés. Les cellules se connectent en série pour former des chaînes NAND. Une chaîne se termine à la ligne Bit Line et à la ligne Source ; chaque porte de contrôle cellulaire se connecte à une ligne Word. Les cellules contrôlées par la même ligne Word forment une page logique. Ensemble, ils forment un bloc, dont les cellules partagent le substrat, de sorte que la plus petite unité d'effacement est un bloc.

<!-- Chinese baseline PDF p.14 -->

![2.6 Principes de base de la NAND: source originale en anglais, page 15](/docs/rockchip-storage-application/assets/en-p015-figure-01.webp)

*2.6 Principes de base de NAND: source originale en anglais, page 15*

![2.6 Principes de base de la NAND: source originale en anglais, page 15](/docs/rockchip-storage-application/assets/en-p015-figure-02.webp)

*2.6 Principes de base de NAND: source originale en anglais, page 15*

<!-- Chinese baseline PDF p.15 -->

Source d'image bitline. Principes de base SLC/MLC/TLC/QLC : Bitline contrôle la charge et le déchargement et donc le niveau bit-cell. Le contrôle de la quantité de charge permet également à une cellule bit de représenter différents niveaux:

- SLC (Cellule à un seul niveau): 1 bit par cellule, deux niveaux logiques 0/1.
- MLC: 2 bits, quatre niveaux 0–3.
- TLC: 3 bits, huit niveaux 0–7.
- QLC : 4 bits, seize niveaux 0-15.

![2.6 Principes de base de NAND: source originale en anglais, page 16](/docs/rockchip-storage-application/assets/en-p016-figure-01.webp)

*2.6 Principes de base de la NAND : source originale en anglais, page 16*

Image provenant d'Internet.

L'échec de charge-stockage des cellules bit provoque des retournements de bits. La structure physique de NAND signifie une tension instable pendant la charge/déchargement et le vieillissement physique dû à l'usure du programme/de l'appareil peut nuire à la rétention de la charge. Les niveaux logiques peuvent alors changer, produisant des retournements de bits. Les utilisateurs peuvent voir des données incorrectes, un comportement anormal du firmware ou une corruption du système de fichiers. Les produits NAND intègrent donc des algorithmes ECC de différentes forces pour prolonger la durée de vie de l'appareil et améliorer la robustesse.

Les caractéristiques du produit NAND découlent de ces principes physiques :

- Mise à jour hors site : la programmation NAND change une cellule seulement de 1 à 0, donc l'effacement est nécessaire avant la reprogrammation. La programmation fonctionne sur les pages, tandis que l'effacement fonctionne sur des blocs contenant plusieurs pages. Mettre à jour la même adresse logique au même emplacement physique nécessiterait l'effacement de chaque mise à jour. Comme l'effacement prend du temps et porte un flash, FTL cartographie généralement les données mises à jour vers un nouvel emplacement.

<!-- Chinese baseline PDF p.16 -->

- endurance limitée en P/E : chaque bloc NAND a une limite de cycle d'effacement fini. Après avoir suffisamment effacé le bloc devient instable, les données écrites deviennent sujettes à des erreurs et l'effacement peut échouer. Les cycles de NAND SLC plus anciens atteignent généralement 100K, alors que les nouveaux procédés introduits pour réduire les coûts de fabrication peuvent avoir une endurance moindre.
- Meilleure performance : contrairement à un disque mécanique, le flash n'a pas de mécanisme mécanique ou de demande, donc l'adresse des frais généraux d'accès est similaire partout. La performance de lecture au hasard SSD est donc beaucoup mieux que celle d'un disque mécanique. Bien que cela suggère des vitesses d'accès égales aléatoires et séquentielles, flash supporte les opérations de cache : les lectures séquentielles peuvent récupérer la page suivante dans les registres internes à l'avance, répondant plus rapidement. L'accès séquentiel est donc plus rapide que l'accès aléatoire.
- Vitesses de lecture/d'écriture inégales : l'injection d'électrons dans la porte flottante (écriture) prend plus de temps que la détection de son état de champ électrique (lecture). FTL essaie donc de minimiser les écrits et les effacements.

### 2.7 Principes fondamentaux de la NOR {#27-basic-principles-of-nor}

Le NOR suit des principes semblables à ceux de la NAND, avec ces principales différences :

- Le mécanisme bit-cell est similaire, mais les deux extrémités de chaque cellule se connectent directement à la ligne Bit et à la ligne Source. C'est plus stable, donc le NOR n'a généralement pas besoin d'ECC pour contrer le vieillissement physique, bien que des retournements de bits très rares restent possibles. Les circuits environnants sont plus complexes, ce qui rend les die plus coûteux à la même capacité.
- Les dimensions des blocs/pages diffèrent de celles de NAND.
- Les unités d'effacement habituelles sont Block et Sector, 64KB et 4KB respectivement.
- L'unité de programmation de base habituelle, page, est 256B.

### 2.8 Dépendance de NAND à l'égard des CCE {#28-nand-dependency-on-ecc}

Intégration RK :

| Type de périphérique | Contrôleur d'hôte | CEC fournie par |
| --- | --- | --- |
| EMMC | Aucun CCE hôte n'est requis | Dispositif EMMC |
| SPI Nand | Pas de CCE | Dispositif SPI NAND |
| SLC Nand | Nand V6 utilise des CCE 16 bits | Contrôleur NandC |
| MLC TLC Nand | Nand V9 utilise des CCE 16 bits ou plus puissants | Contrôleur NandC |

Remarque : certains appareils SLC NAND incluent ECC. D'autres appareils PP NAND n'intègrent pas ECC et dépendent du contrôleur ECC.

### 2.9 Blocs défectueux en usine en NAND {#29-factory-bad-blocks-in-nand}

En raison des caractéristiques physiques du NAND flash, la fabrication permet une proportion de mauvais blocs d'usine. Les marqueurs de mauvais blocs d'usine sont inscrits dans une zone flash désignée, habituellement le premier octet de rechange (également appelé zone OOB). Ces marqueurs ne doivent normalement pas être détruits. W25N01GV SPI NAND est une exception.

<!-- Chinese baseline PDF p.17 -->

### 2.10 Erreurs d'endurance et de CCE {#210-nand-endurance-and-ecc-errors}

L'endurance éclair NAND est généralement caractérisée par des cycles P/E (effacement/écriture). Les dispositifs peuvent échouer après un certain nombre. Dans les tests de la source, certains dispositifs de mauvaise qualité ont montré des anomalies autour de 30K cycles. Si cela diffère des spécifications du fabricant, il est conseillé aux clients de contacter le fabricant pour le diagnostic.

Près de la fin de la vie, les avertissements comprennent généralement:

- Les retournements de bits de lecture atteignent le niveau nécessitant un rafraîchissement.
- Les données demeurent valides et le fonctionnement est normal.

Au cours de la vie de NAND ou au-delà, les anomalies possibles comprennent :

- Les retournements de bits de lecture nécessitent un rafraîchissement; les données sont toujours valides et le fonctionnement normal.
- Lire les rapports de données ECC échoue: les données sont invalides. Les relevés de bas niveau peuvent causer une utilisation élevée du CPU thread.
- La perte partielle de données entraîne des défauts de la couche supérieure.
- Effacer/écrire la défaillance : le bloc est marqué mauvais sans affecter l'utilisation ou la perte de données.

### 2.11 Technologies clés dans les algorithmes NAND FTL {#211-key-technologies-in-nand-ftl-algorithms}

- Mappage d'adresses : un périphérique flash est une boîte noire contenant NAND flash et FTL. Les applications utilisent des adresses logiques, qui FTL map à des adresses physiques tout en suivant l'emplacement de données les plus récents pour chaque adresse logique.
- Collecte de déchets : lorsque les données sont écrites, certaines données dans les blocs deviennent invalides. Les données valides sont déplacées et le bloc est effacé pour recevoir de nouvelles données.
- Porter le nivellement et la gestion des blocs défectueux : chaque bloc a une endurance P/E limitée. Certains blocs pourraient être utilisés à plusieurs reprises et endommagés, alors que les blocs rarement accessibles restent intacts. FTL équilibre donc l'utilisation par la collecte des ordures et la gestion des blocs libres; idéalement, tous les blocs atteignent ensemble leur seuil d'usure. Comme le flash contient des blocs défectueux d'usine et que des blocs supplémentaires peuvent se dégrader pendant l'utilisation, FTL évite les blocs inutilisables et copie rapidement les données des blocs instables vers des emplacements stables.

### 2.12 Évolution des solutions NAND (PP NAND et SPI NAND) {#212-evolution-of-nand-solutions-pp-nand-and-spi-nand}

- Les premiers produits RK ne supportaient que la solution FTL rkflash, principalement RK3326, RK3308 et RV1108.
- Les besoins des clients en matière de flashage UBIFS, MTD et programmateur ont nécessité le cadre de stockage-pilote MTD.
- À partir de RK3308, les pilotes, algorithmes et systèmes de fichiers de cette approche sont open source; il se distingue donc en interne de la solution open source comme la solution open source MTD.
- RK3308 fournit le pilote de bas niveau; les clients capables intègrent eux-mêmes les couches supérieures.
- L'équipe produit RK3308 a fourni précédemment la configuration SDK pour une solution PP SLC NAND MTD open-source.
- Les SDK ont ensuite été entièrement transférés vers le logiciel libre MTD avec un soutien et des conseils plus détaillés :

<!-- Chinese baseline PDF p.18 -->

RV1126, RK3568 et les puces ultérieures.

### 2.13 Contrôleurs d'hôte Flash {#213-flash-host-controllers}

#### 2.13.1 Régulateur SFC {#2131-sfc-controller}

Le contrôleur flash série (SFC) contrôle le transfert de données entre le système de puces et les périphériques flash série NOR/NAND. Caractéristiques:

- Soutien du SPI NOR et du SPI NAND.
- Transferts SPI NOR 1-, 2- et 4 fils.
- Transferts DMA.

#### 2.13.2 Contrôleur FSPI {#2132-fspi-controller}

FSPI (Flexible Serial Peripheral Interface) est un contrôleur de transfert en série flexible et une nouvelle conception SFC. Son nom a été modifié pour refléter la gamme modifiée de dispositifs pris en charge. Principales caractéristiques:

- SPI NOR, SPI NAND et SPI-protocole PSRAM et SRAM.
- Transfert SPI NOR 1-, 2- et 4 fils; version 8 et plus tard supportent le transfert DDR 8 fils.
- Technologie XIP.
- Transfert DMA.

#### 2.13.3 Régulateur NandC {#2133-nandc-controller}

NandC transfère des données entre le flash NAND et la puce principale, supportant les transferts directs comme un maître de bus AHB. RK a principalement deux versions pour différentes applications: le NandC V9 richement intégré et le NandC V6 simplifié, plus petite zone. Une puce sélectionne généralement sa version NandC selon le positionnement du marché. NandC V6 prend en charge uniquement SLC NAND et est habituellement utilisé pour les produits de stockage de petite capacité, généralement SLC NAND sous 512MB. NandC V9 prend en charge MLC et TLC et peut servir des produits de stockage de plus grande capacité.

#### 2.13.4 Interface SPI à usage général {#2134-general-purpose-spi-interface}

FSPI est une interface SPI dédiée. Les SoC RK ont généralement plusieurs interfaces SPI à usage général qui peuvent connecter des flashs SPI externes, mais les périphériques de ces interfaces ne peuvent normalement pas servir de bootdev.

### 2.14 Statistiques SPI sur les sorties éclairs {#214-spi-flash-output-delay-statistics}

Résumé:

<!-- Chinese baseline PDF p.19 -->

|  | 1.8 V | 3.3 V | 1.65-3.6 |
| --- | --- | --- | --- |
| FORESEE |  | < 8 ns |  |
| BIWIN |  | < 9 ns |  |
| Dosilicium | <10 ns | <8 ns |  |
| ESMT |  | <8 ns |  |
| Toshiba |  | <6 ns |  |
| WINBONG |  | <7 ns |  |
| MXIC |  | <8 ns |  |
| MXIC (SPI NOR) |  |  | <12 ns(30 pf)<10 ns(15 pf) |

Remarque : consultez la fiche technique de l'appareil; ce tableau est uniquement à titre de référence.

<!-- Chinese baseline PDF p.20 -->

## 3. Validation des dispositifs de stockage {#3-storage-device-validation}

### 3.1 Aperçu de la validation NAND/SPI NAND/SPI NOR {#31-overview-of-slc-nandspi-nandspi-nor-validation}

Explication de vérification : les dispositifs de petite capacité sont relativement stables et généralement bien compatibles avec le contrôleur principal. La plupart des appareils ne reçoivent donc que des vérifications fonctionnelles; leur fiabilité et leur stabilité dépendent principalement de tests et de rapports de fabrication approfondis.

**1.** Vérification fonctionnelle

**2.** Vérification de base de la fiabilité du cycle de vie des produits

**3.** Compatibilité du logiciel et vérification de la stabilité

| Type de stockage | Validation fonctionnelle | Validation de la fiabilité du dispositif | Compatibilité et validation de stabilité du logiciel |
| --- | --- | --- | --- |
| IPV non plus | Y | N*1 | N |
| SPI Nand | Y | Y | À déterminer*2 |
| SLC Nand | Y | N*3 | À déterminer*2 |

Remarques :

**1.** SPI NOR ne reçoit de vérification fonctionnelle que parce qu'elle est relativement stable et compatible, et le comportement aux limites nécessite un volume d'essai très important. La fiabilité et la stabilité sont garanties par le fabricant de composants.

**2.** À déterminer: les essais correspondants ne sont effectués que pour les appareils présentant des modifications majeures de compatibilité ou des versions de stockage-pilotes mises à jour substantiellement. Habituellement, ces essais ne sont pas effectués.

**3.** Pour SLC NAND, ECC est principalement fourni par le contrôleur RK NAND, avec une correction jusqu'à 16bits/1KB. Cela offre une redondance importante et une stabilité élevée, de sorte qu'aucune vérification de fiabilité du dispositif n'est effectuée; la fiabilité et la stabilité sont garanties par le fabricant.

Méthodes de vérification:

**1.** Vérification fonctionnelle : compatibilité du contrôleur, démarrage réussi du système, fonctions de base normales et test de contrainte éclair passé de 10 boucles.

**2.** Vérification de la fiabilité de l'appareil. Essai de rétention : après avoir appliqué une certaine proportion de cycles P/E pour clignoter, effectuer un essai à haute température pour simuler la durée de vie du produit.

**3.** Vérification inattendue de la compatibilité et de la stabilité des logiciels; il est recommandé de tester le produit en question.

Essai de perte de puissance:

- Coupez la puissance une fois par minute.
- Démarrez dans Linux après l'alimentation.
- Pendant le fonctionnement, lire/écrire en continu avec dd sans comparaison, principalement tester l'intégrité de la migration des données FTL.

<!-- Chinese baseline PDF p.21 -->

Continuer pendant 7 jours, répondant aux besoins de base de la plupart des produits : environ 10K opérations de lecture/écriture et environ 10 000 coupures d'électricité.

### 3.2 Aperçu des exigences de présentation d'échantillons flash RK {#32-overview-of-rk-flash-sample-submission-requirements}

#### 3.2.1 Préalables de validation {#321-validation-prerequisites}

Informations générales:

**1.** Le stockage à petite capacité comprend le flash SLC PP NAND, SPI NAND et SPI.

**2.** Prioriser la soumission des appareils traditionnels actuellement en vente.

**3.** Ce canal vérifie les pilotes; il ne contient pas actuellement de recommandations relatives aux entreprises.

**4.** La liste de support de stockage de petite capacité est habituellement mise à jour tous les 1–2 mois. Le temps réel de vérification de l'appareil varie, mais la vérification est effectuée avant la mise à jour de la liste.

**5.** Soumettre au moins 10 pcs avec la fiche technique correspondante.

**6.** Privilégier les appareils dont les clients ont besoin d'urgence.

Notes spéciales pour SPI NAND:

**1.** L'appareil doit comprendre son propre module ECC; sinon, il n'est pas pris en charge parce que le contrôleur RK n'intègre pas un module ECC.

**2.** Il ne doit pas y avoir de blocs défectueux consécutifs à la queue flash, ou les informations de la queue de mauvais blocs-table seront endommagées. Si cela ne peut être résolu, l'appareil ne peut pas être supporté.

**3.** Un bloc de plan impair doit être sélectionnable sans bits de sélection plan. Certains appareils utilisent une structure à deux plans et nécessitent des bits de sélection plan dans l'adresse transmise pour sélectionner des données de plan impair. Ces dispositifs présentent des problèmes de compatibilité RK-platform nécessitant une adaptation du pilote et ne sont pas recommandés.

Notes spéciales pour SPI NOR:

**1.** SPI NOR exige tRST plus court que 200us.

#### 3.2.2 Procédure de validation {#322-validation-procedure}

Les essais internes de fonctionnement et de contrainte vérifient la compatibilité entre le dispositif et le régulateur. La stabilité du dispositif et les performances d'essai de résistance demeurent soumises aux spécifications du fabricant. La vérification est effectuée uniquement sur des plates-formes représentatives. Les contrôleurs de stockage RK de petite capacité utilisent IP compatible, donc la vérification RK3568 couvre la plupart des SoC avec le contrôleur correspondant. Par exemple, SPI NAND vérifié sur RK3568 est compatible avec RV1126 et RK3308.

#### 3.2.4 Livraison du patch client {#324-customer-patch-delivery}

Les nouveaux composants flash, en particulier le flash SPI, nécessitent normalement un patch code source après vérification. Les clients ayant besoin d'un support de pilote devraient soulever un problème sur la plate-forme de rétroaction RK Redmine; un paquet patch sera ensuite fourni en ligne.

<!-- Chinese baseline PDF p.22 -->

## 4. Débit de démarrage du périphérique {#4-device-boot-flow}

Le processus de démarrage est la séquence logicielle depuis le démarrage du système jusqu'au démarrage terminé. La figure suivante montre le démarrage de Linux :

![4. Flux de démarrage du périphérique: source originale en anglais, page 24](/docs/rockchip-storage-application/assets/en-p024-vector-01.webp)

*4. Flux de démarrage du périphérique: source originale en anglais, page 24*

<!-- Chinese baseline PDF p.23 -->

### 4.1 Support de démarrage RK SoC BOOTROM {#41-rk-soc-bootrom-boot-support}

| Puce | Emmmc Boot | Nand Boot | SPI NAND Boot | Démarrage SD | SPI NOR Boot |
| --- | --- | --- | --- | --- | --- |
| RV1108 | Y | Y | Y | Y | Y |
| RV1126/RV1109 | Y | Y | Y | Y | Y |
| RK2108 | Y | N | N | N | Y |
| RK2206 | Y | N | N | Y | Y |
| RK3036 | Y | Y | Y | Y | Y |
| RK3126C | Y | Y | Y*1 | Y | Y |
| RK3128 | Y | Y | Y | Y | Y |
| RK3229 | Y | Y | Y*1 | Y | Y |
| RK3288 | Y | Y | Y | Y | Y |
| RK3308 | Y | Y | Y | Y | Y |
| RK3326/PX30 | Y | Y | Y*1 | Y | Y |
| RK3328 | Y | N | Y*1 | Y | Y |
| RK3368/PX5 | Y | Y | Y*1 | Y | Y*1 |
| RK3399 | Y | N | Y*1 | Y | Y |
| RK3568/RK3566 | Y | Y | Y | Y | Y |
| RK3588 | Y | N | Y | Y | Y |
| RV1106/RV1103 | Y | N | Y | Y | Y |
| RK3528 | Y | N | Y | Y | Y |
| RK3562 | Y | N | Y | Y | Y |

*1: pris en charge par le matériel de puces mais pas par le paquet de développement SDK publié.

<!-- Chinese baseline PDF p.24 -->

### 4.2 Spécifications d'interface de stockage et d'interface SoC RK {#42-rk-soc-storage-interface-specifications}

| AP | NANDC | SPI0 | SPI1 | SPI2 | SFC | SD | SDIO | EMMC | USB0 | USB1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RK3188 | 60 bits MLC SLC | Boot |  | - | - | SD 3.0 | SDIO 3.0 | SD50 DDR50 | 2.0 Hôte | 2,0 OTG |
| RK3128 | 60 bits MLC SLC |  | - | - | Boot | SD 3.0 | SDIO 3.0 | SD50 DDR50 | 2.0 Hôte | 2,0 OTG |
| RK3126 | 60 bits MLC SLC |  | - | - | Boot | SD 3.0 | SDIO 3.0 | SD50 DDR50 | 2.0 Hôte | 2,0 OTG |
| RK3036 | 60 bits MLC SLC |  | - | - | Boot | SD 3.0 | SDIO 3.0 | SD50 DDR50 | 2.0 Hôte | 2,0 OTG |
| RK3288 | 60 bits MLC SLC |  |  | Boot | - | SD 3.0 | SDIO 3.0 | HS200 | 2.0 Hôte | 2,0 OTG |
| RK3399 | - | - | Boot | - | - | SD 3.0 | SDIO 3.0 | HS400 HS200 | 3.0 TYPEC D'OTG | 3.0 TYPEC D'OTG |
| RK3368 | 60 bits MLC SLC |  |  |  | Boot | SD 3.0 | SDIO 3.0 | HS200 | 2.0 Hôte | 2,0 OTG |
| RK3228 RK3229 | 60 bits MLC SLC | Boot | - | - | - | SD 3.0 | SDIO 3.0 | HS200 | 2.0 Hôte | 2,0 OTG |
| RK3328 | - |  |  | Boot |  | SD 3.0 | SDIO 3.0 | HS200 | 2.0 Hôte | 3.0 OTG |
| RK3228H | - |  |  | Boot |  | SD 3.0 | SDIO 3.0 | HS200 | 2.0 Hôte | 3.0 OTG |
| RK3128X | 60 bits MLC SLC | Boot | - | - | - | SD 3.0 | SDIO 3.0 | SD50 DDR50 | 2.0 Hôte | 2,0 OTG |
| RV1107 RV1108 | 16 bits SLC |  |  |  | Boot | SD 3.0 | SDIO 3.0 | HS200 | - | 2,0 OTG |
| RV1109 RV1126 | 16 bits SLC |  |  |  | Boot | SD 3.0 | SDIO 3.0 | HS200 | - | 2,0 OTG |
| RK3308 | 16 bits SLC |  |  |  | Boot | SD 3.0 | SDIO 3.0 | HS200 |  |  |
| RK3326 | 70bits TLC MLC SLC |  |  |  | Boot | SD 3.0 | SDIO 3.0 | HS200 |  |  |
| RKPX3 | 60 bits MLC SLC | Boot |  | - | - | SD 3.0 | SDIO 3.0 | SD50 DDR50 | 2.0 Hôte | 2,0 OTG |
| RKPX3SE | 60 bits MLC SLC |  |  |  | Boot | SD 3.0 | SDIO 3.0 | SD50 DDR50 |  |  |
| RKPX5 | 60 bits MLC SLC |  |  |  | Boot | SD 3.0 | SDIO 3.0 | HS200 | 2.0 Hôte | 2,0 OTG |
| RKPX30 | 70bits TLC MLC SLC |  |  |  | Boot | SD 3.0 | SDIO 3.0 | HS200 |  |  |
| RK1608 | - | Boot | - | - | - | - | - | - |  |  |
| RK1808 | - |  |  |  | Boot | - | - | HS200 |  |  |

<!-- Chinese baseline PDF p.25 -->

| AP | NANDC | SPI0 | SPI1 | SPI2 | SFC | SD | SDIO | EMMC | USB0 | USB1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RK3568 RK3566 | 70bits TLC MLC SLC |  |  |  | Boot | SD 3.0 | SDIO 3.0 | HS200 | 2.0 Hôte | 3.0 OTG |
| RK3588 | - | - | - | - | Boot | SD 3.0 | SDIO 3.0 | HS400 | 2.0 Hôte | 3.0 OTG |
| RV1106/RV1103 | - | - | - | - | Boot | SD 3.0 | - | HS50 |  |  |
| RK3528 | - | - | - | - | Boot | SD 3.0 | SDIO 3.0 | HS400 | 2.0 Hôte | 3.0 OTG |
| RK3562 | - | - | - | - | Boot | SD 3.0 | SDIO 3.0 | HS400 | 2.0 Hôte | 3.0 OTG |

Note : -Boot , dans une entrée de table SPIx ou SFC, BOOTROM peut démarrer à partir de cette interface SPI/SFC.

### 4.3 Flux de BOOTROM {#43-bootrom-flow}

Après l'activation d'une puce RK, le premier code exécuté est un code de masque immuable intégré à la puce : BOOTROM. Le PA et le MCU l'intègrent. BOOTROM fonctionne en premier, détecte le stockage périphérique et charge son code Loader. L'ordre des sondes diffère par puce. Le logigramme suivant est un exemple de démarrage BOOTROM:

![4.3 Flux de BOOTROM: source originale en anglais, page 28](/docs/rockchip-storage-application/assets/en-p028-vector-01.webp)

*4.3 Flux de BOOTROM: source originale en anglais, page 28*

![4.3 Flux de BOOTROM: source originale en anglais, page 29](/docs/rockchip-storage-application/assets/en-p029-vector-01.webp)

*4.3 Flux de BOOTROM: source originale en anglais, page 29*

<!-- Chinese baseline PDF p.27 -->

Remarques :

- Certains puces utilisent différents niveaux d'entrée ADC-key pour sélectionner le stockage des sondes BOOTROM. Si cette sonde échoue, le périphérique entre en mode maskrom directement.
- La détection de stockage lit normalement un ID de périphérique pour confirmer qu'un périphérique externe est présent.
- Si aucun firmware valide n'est détecté sur un appareil, le mode maskrom attend le téléchargement du firmware sur une interface désignée comme USB/UART. Toutes les puces ne prennent pas en charge la mise à niveau USB/UART.

<!-- Chinese baseline PDF p.28 -->

Commande de démarrage BOOTROM pour chaque puce

| AP | Numéro 1 | Numéro 2 | N°3 | Numéro 4 | Numéro 5 | Numéro 6 |
| --- | --- | --- | --- | --- | --- | --- |
| RK3188 | SD0 | NAND | SPI NOR(SPI0) | NAND (SPI0) | EMMC | USB |
| RK3128 | NAND | EMMC | SPI NOR(SFC) | NAND (SFC) | SD0 | USB |
| RK3126(B) | NAND | EMMC | SPI NOR(SFC) | NAND (SFC) | SD0 | USB |
| RK3036 | NAND | EMMC | SPI NOR(SFC) | NAND (SFC) | SD0 | USB |
| RK3288 | NAND | EMMC | SPI NOR(SPI2) | NAND (SPI2) | SD0 | USB |
| RK3399 | SPI NOR(SPI2) | NAND (SPI2) | EMMC | SD0 | USB | -- |
| RK3368 | NAND | EMMC | SPI NOR(SFC) | NAND (SFC) | SD0 | USB |
| RK3228/9 | NAND | EMMC | SPI NOR(SPI2) | NAND (SPI2) | SD0 | USB |
| RK3328 | EMMC | SPI NOR(SPI2) | NAND (SPI2) | SD0 | USB | -- |
| RK3228H | EMMC | SPI NOR(SPI2) | NAND (SPI2) | SD0 | USB | -- |
| RK3128X/H | NAND | EMMC | SPI NOR(SPI2) | NAND (SPI2) | SD0 | USB |
| RV1107/8 | NAND | EMMC | SPI NOR(SFC) | NAND (SFC) | SD0 | USB |
| RV1109 | SPI NOR(SFC) | NAND (SFC) | NAND | EMMC | SD0 | USB |
| RV1126 | SPI NOR(SFC) | NAND (SFC) | NAND | EMMC | SD0 | USB |
| RK3308 | NAND | EMMC | SPI NOR(SFC) | NAND (SFC) | SD0 | USB |
| RK3326 | NAND | EMMC | SPI NOR(SFC) | NAND (SFC) | SD0 | USB |
| RKPX3 | SD0 | NAND | SPI NOR(SPI0) | NAND (SPI0) | EMMC | USB |
| RKPX3SE | NAND | EMMC | SPI NOR(SFC) | NAND (SFC) | SD0 | USB |
| RKPX5 | NAND | EMMC | SPI NOR(SFC) | NAND (SFC) | SD0 | USB |
| RKPX30 | NAND | EMMC | SPI NOR(SFC) | NAND (SFC) | SD0 | USB |
| RK1608 | ÉLÈVEMENT DE L'ISP | SPI NOR(SPI2) | NAND (SPI2) | -- | -- | -- |
| RK1808 | ÉLÈVEMENT DE L'ISP | SPI NOR(SFC) | NAND (SFC) | EMMC | USB | -- |
| RK3399PRO | SPI NOR(SPI2) | NAND (SPI2) | EMMC | SD0 | USB | -- |
| RK3568 | SPI NOR(SFC) | NAND (SFC) | NAND | EMMC | SD0 | USB |
| RK3566 | SPI NOR(SFC) | NAND (SFC) | NAND | EMMC | SD0 | USB |
| RK3588 | SPI NOR(SFC) | NAND (SFC) | EMMC-- | SD0 | USB |  |
| RV1106/RV1103 | SPI NOR(SFC) | NAND (SFC) | EMMC-- | SD0 | USB/UART |  |
| RK3528 | SPI NOR(SFC) | NAND (SFC) | EMMC-- | SD0 | USB |  |
| RK3562 | SPI NOR(SFC) | NAND (SFC) | EMMC-- | SD0 | USB |  |

<!-- Chinese baseline PDF p.29 -->

### 4.4 Débit du préchargeur {#44-pre-loader-flow}

Une construction RK SDK produit normalement une image MiniloaderAll.bin. Elle a deux fonctions principales : guider le firmware en graver et graver l'image de la BID. L'image de la BID est l'image efficace déballée de MiniloaderAll.bin, également appelée idblock, et est finalement écrite pour flasher. Elle paquet normalement ddr.bin avec une image Pre Loader; certaines puces prennent en charge des images fonctionnelles supplémentaires. Il existe actuellement trois types principaux de Pre Loader dans la source: miniloader source fermée, U-Boot SPL et chargeur.

#### 4.4.1 Minichargeur {#441-miniloader}

Introduction: miniloader est un firmware préchargeur RK à source fermée, normalement emballé avec ddr.bin et usbplug.bin comme loader.bin, avec la structure suivante:

![4.4.1 Minichargeur: source originale en anglais, page 31](/docs/rockchip-storage-application/assets/en-p031-figure-01.webp)

*4.4.1 Minichargeur: source originale en anglais, page 31*

Commentaires:

**1.** ddr.bin: firmware d'initialisation DDR, abrégé 471.

**2.** usbplug.bin: firmware d'exécution pour guider la gravure de firmware, abrégé 472.

**3.** miniloader.bin: firmware Pre Loader source fermé.

**4.** MiniloaderAll.bin: Nom de fichier standard SDK, en fait le loader.bin emballé pour la puce correspondante.

**5.** Lors de la mise à jour, les outils RK extraient idblock.bin de loader.bin, le mettent à jour et maintiennent plusieurs sauvegardes.

**6.** paquets idblock ddr.bin avec Pre Loader; dans la variante source fermée, Pre Loader signifie miniloader.bin.

<!-- Chinese baseline PDF p.30 -->

Paquet Miniloader en utilisant le dépôt rkbin. Pour RK3308, entrez le répertoire SDK rkbin et générer rk3308_loader_v1.xx.1xx.bin:

```text
./tools/boot_merger ./RKBOOT/RK3308MINIALL.ini .
./tools/boot_merger ./RKBOOT/RK3308MINIALL_WO_FTL.ini . /* 尾缀为 _WO_FTL ⽂件、为开源存储⽅案选
⽤的 Pre Loader，⽂件系统选择ubifs或者jaffs2 */
./tools/boot_merger ./RKBOOT/RK3326MINIALL_SLC.ini . /* 尾缀为 _SLC ⽂件、为⼩容量存储（SLC
Nand、SPI Nand、SPI Nor）⽅案专⽤的 Pre Loader，内带rk ftl算法，不⽀持ubifs */
```

Comme BOOTROM, Pre Loader sonde différents périphériques de stockage pour prendre en charge différents types de stockage:

![4.4.1 Minichargeur: source originale en anglais, page 32](/docs/rockchip-storage-application/assets/en-p032-vector-02.webp)

*4.4.1 Minichargeur: source originale en anglais, page 32*

Comme le code est une source fermée, les utilisateurs ne peuvent pas changer l'ordre de démarrage eux-mêmes.

Flux de démarrage:

![4.4.1 Minichargeur: source originale en anglais, page 33](/docs/rockchip-storage-application/assets/en-p033-vector-01.webp)

*4.4.1 Minichargeur: source originale en anglais, page 33*

<!-- Chinese baseline PDF p.31 -->

#### 4.4.2 U-boot spl {#442-u-boot-spl}

Pour le support de puces, voir Rockchip-Developer-Guide-UBoot-nextdev-CN. Le support NAND et SPI NAND utilise uniquement des pilotes NAND open-source sans FTL; UBIFS est recommandé.

Introduction:

![4.4.2 u-boot spl: source originale en anglais, page 34](/assets/localized/figures/en/c65067f8aa2575333a5a.webp)

*4.4.2 u-boot spl: source originale en anglais, page 34*

Commentaires:

**1.** ddr.bin: firmware d'initialisation DDR, abrégé 471.

**2.** usbplug.bin: firmware d'exécution pour guider la gravure de firmware, abrégé 472.

**3.** spl.bin: firmware SPL construit à partir de la source U-Boot, sortie sous spl/u-boot-spl.bin sous le répertoire U-Boot.

**4.** MiniloaderAll.bin : le nom de fichier standard SDK, en fait le paquet correspondant spécifique à la puce spl_loader.bin.

**5.** Lors de la mise à jour, les outils RK extraient idblock.bin de loader.bin, le mettent à jour et maintiennent plusieurs sauvegardes.

**6.** paquets idblock ddr.bin avec Pre Loader. Dans la variante SPL, Pre Loader est u-boot-spl.bin. RK SDK construit périodiquement u-boot-spl.bin et le stocke dans le répertoire rkbin correspondant sous rkxxxx_spl_vx.xx.bin.

**7.** L'outil de mise à jour PC maintient deux copies d'image idblock pour flash SLC NAND/SPI et cinq copies pour d'autres stockages.

En gardant à l'esprit le processus BOOTROM, interpréter -Chargez xxx.bin et exécutez la fonction xxx de la façon suivante. Brûlure de micrologiciel:

- BOOTROM charge ddr.bin pour initialiser le DDR.
- BOOTROM charge usbplug.bin et utilise le firmware USB pour graver.

Démarrage & #160;:

<!-- Chinese baseline PDF p.32 -->

- BOOTROM charge ddr.bin pour initialiser le DDR.
- BOOTROM charge spl.bin pour effectuer les fonctions de chargeur et charger le firmware suivant.

Certaines puces emballent également mcu.bin et PCIe.bin dans idblock avec un comportement et un but similaires : pré-charger le pré-chargeur.

Ordre de la sonde de stockage SPL:

![4.4.2 u-boot spl: source originale en anglais, page 35](/docs/rockchip-storage-application/assets/en-p035-vector-01.webp)

*4.4.2 U-boot spl: source originale en anglais, page 35*

Remarques :

- SPL peut activer le démarrage de la carte SD : lorsqu'une carte avec firmware valide est trouvée, le firmware suivant est chargé à partir de lui pour terminer le démarrage du SD.
- Le firmware SPL supportant les atags priorise le stockage détecté avec succès par BOOTROM ; voir le guide de développement U-Boot pour les détails des atags.

Journal SPL lié au stockage :

```text
U-Boot SPL 2017.09-gcc781e0266-230509-dirty #ldq (Nov 24 2023 - 00:15:39)
unknown raw ID 0 0 0
unrecognized JEDEC id bytes: 00, 00, 00
Trying to boot from MMC2
MMC: no card present
mmc_init: -123, time 0
spl: mmc init failed with error: -123
Trying to boot from MMC1                # bootdev 探测结果：MMC2(SD Card)、MMC1(EMMC)、
MTD0(SLC Nand)、MTD1(SPI Nand)、MTD2(SPI Nor)
No misc partition
Trying fit image at 0x4000 sector
```

Flux de démarrage:

![4.4.2 u-boot spl: source originale en anglais, page 36](/docs/rockchip-storage-application/assets/en-p036-vector-01.webp)

*4.4.2 U-boot spl: source originale en anglais, page 36*

> Ajout de source anglaise : les pages 36 à 37 contiennent une paire de sonde de charge supplémentaire et de flux de démarrage après le texte SPL, répété dans la section de charge ultérieure. La source chinoise n'a pas de chiffres à cette position. Ils sont conservés ci-dessous dans l'ordre source; leur placement ne permet pas d'établir qu'ils décrivent un flux SPL distinct.

![4.4.2 u-boot spl: source originale en anglais, page 36](/docs/rockchip-storage-application/assets/en-p036-vector-02.webp)

*4.4.2 U-boot spl: source originale en anglais, page 36*

![4.4.2 U-boot spl: source originale en anglais, page 37](/docs/rockchip-storage-application/assets/en-p037-vector-01.webp)

*4.4.2 U-boot spl: source originale en anglais, page 37*

<!-- Chinese baseline PDF p.33 -->

#### 4.4.3 Chargeur {#443-loader}

Les plateformes supportées comprennent RV1107, RV1108, RK3036, RK3128 et RK3229. Ce chargeur sert généralement le stockage de petite capacité et booste le noyau directement sans U-Boot.

| Puce | SD CARD | NAND SLC | EMMC | SPI NOR | SPI-NAND |
| --- | --- | --- | --- | --- | --- |
| RV1107/8 | Pris en charge | Pris en charge | Pris en charge | Pris en charge | Pris en charge |
| RK3036 | Pris en charge | Appui technique*1 | Appui technique*1 | Pris en charge | Pris en charge |
| RK3128 | Pris en charge | Appui technique*1 | Appui technique*1 | Pris en charge | Pris en charge |
| RK3229 | Pris en charge | Appui technique*1 | Appui technique*1 | Pris en charge | Non pris en charge |

*1: Les projets RK3036, RK3128 et RK3229 utilisant SLC NAND ou EMMC utilisent généralement un minichargeur directement.

Ordre de la sonde de stockage:

![4.4.3 Chargeur: source originale en anglais, page 38](/docs/rockchip-storage-application/assets/en-p038-vector-02.webp)

*4.4.3 chargeur: source originale en anglais, page 38*

Flux de démarrage:

![4.4.3 Chargeur: source originale en anglais, page 39](/docs/rockchip-storage-application/assets/en-p039-vector-01.webp)

*4.4.3 chargeur: source originale en anglais, page 39*

<!-- Chinese baseline PDF p.35 -->

## 5. Partition et stockage des données {#5-partitions-and-data-storage}

### 5.1 Stockage des données {#51-data-storage}

#### 5.1.1 Introduction à la traduction des adresses {#511-introduction-to-address-translation}

La plupart des périphériques de stockage ne sont pas planes : une adresse logique du secteur utilisateur (LBA) est traduite en une adresse physique du secteur flash (PBA). Cette cartographie est FTL (Flash Translation Layer), qui explique l'usure, les mauvais blocs et la collecte des ordures. Avec ou sans FTL, les utilisateurs et les fichiers doivent considérer uniquement les adresses logiques; logiciel gère la traduction. Pour un accès à l'adresse du secteur 0x4000, la relation est :

![5.1.1 Introduction à la traduction de l'adresse: source originale en anglais, page 40](/docs/rockchip-storage-application/assets/en-p040-figure-01.webp)

*5.1.1 Introduction à la traduction de l'adresse: source originale en anglais, page 40*

Pour un accès entre le système de fichiers et l'adresse secteur 0x4000, la traduction d'adresse est :

<!-- Chinese baseline PDF p.36 -->

![5.1.1 Introduction à la traduction de l'adresse: source originale en anglais, page 41](/docs/rockchip-storage-application/assets/en-p041-figure-01.webp)

*5.1.1 Introduction à la traduction de l'adresse: source originale en anglais, page 41*

<!-- Chinese baseline PDF p.37 -->

#### 5.1.2 Partitions et adresses logiques des données {#512-partitions-and-logical-data-addresses}

![5.1.2 Partitions et adresses logiques des données: source originale en anglais, page 42](/docs/rockchip-storage-application/assets/en-p042-figure-01.webp)

*5.1.2 Partitions et adresses logiques des données : source originale en anglais, page 42*

### 5.2 Mise en page des tableaux de partition {#52-partition-table-layouts}

Les solutions de stockage RK ont trois types de partition-table qui peuvent être stockés dans une partition de stockage : la partition MTD, la partition GPT et la partition RK. Voir Rockchip_Introduction_Partition pour plus de détails.

| Partition | Descriptif | Plates-formes applicables | Restrictions |
| --- | --- | --- | --- |
| Partition MTD | Définie dans le paramètre et passée à travers cmdline; ne supporte plus à partir de uboot-next | Tous les AP*1 | Nécessite une partition séparée |
| GPT | Table de partitions EFI GUID; supportée par uboot-next | Tous les AP*2 | Utilise un peu plus de ressources |
| partition RK | Basé sur le TPG; principalement pour le stockage de petites capacités pour économiser des ressources | RV1107/8, MCU | Spécifique à la RK, non universelle |

*1: les plateformes de la branche uboot-next ne prennent plus en charge la partition MTD; une adaptation est nécessaire si nécessaire.

<!-- Chinese baseline PDF p.38 -->

*2: les plateformes uboot-next utilisent GPT par défaut; d'autres types de table nécessitent une adaptation.

#### 5.2.1 Partition MTD {#521-mtd-partition}

Voir Rockchip_Developer_Guide_Linux_Flash_Open_Source_Solution_CN.md.

#### 5.2.2 TPG {#522-gpt}

GPT est configuré à travers un fichier de paramètres, avec une structure similaire à la partition MTD. Quatre différences sont à signaler:

**1.** Définissez le TYPE au TPG.

**2.** Ne définissez pas de partition de paramètres; même si elle est définie, elle n'est pas utilisée.

**3.** Ajouter le mot-clé à la dernière partition.

**4.** Spécifiez les UUID rootfs; les valeurs par défaut de SDK peuvent différer, et il doit correspondre à l'UUID rootfs défini dans DTS.

```text
FIRMWARE_VER:8.1
MACHINE_MODEL:RK3326
MACHINE_ID:007
MANUFACTURER: RK3326
MAGIC: 0x5041524B
ATAG: 0x00200800
MACHINE: 3326
CHECK_MASK: 0x80
PWR_HLD: 0,0,A,0,1
TYPE: GPT /* GPT 分区 */
CMDLINE:mtdparts=rk29xxnand:0x00002000@0x00004000 (uboot),0x00002000@0x00006000(trust),0x00002000@0x00008000 (misc),0x00008000@0x0000a000 (resource),0x00010000@0x00012000(kernel),0x00010000@0x00022000 (boot),0x00020000@0x00032000 (recovery),0x00038000@0x00052000(backup),0x00002000@0x0008a000 (security),0x000c0000@0x0008c000(cache),0x00300000@0x0014c000 (system),0x00008000@0x0044c000(metadata),0x000c0000@0x00454000 (vendor),0x00040000@0x00514000 (oem),0x00000400@0x00554000(frp),-@0x00554400 (userdata:grow)
uuid:rootfs=614e0000-0000-4b53-8000-1d28000054a9
```

Procédure de mise à niveau GPT:

**1.** L'outil lit les définitions de partition à partir du paramètre.

**2.** Il obtient la capacité de stockage du chargeur.

**3.** Il redimensionne la dernière partition et crée un fichier de table GPT.

**4.** Il écrit la table à l'adresse de stockage 0 et l'adresse -33 à la queue.

Note 1: le fichier de paramètres lui-même n'est pas écrit au stockage.

<!-- Chinese baseline PDF p.39 -->

#### 5.2.3 partition RK {#523-rk-partition}

La partition RK est une table personnalisée avec une structure similaire à GPT, une faible utilisation des ressources et une initialisation plus rapide, principalement utilisée sur les plateformes RV1107/8 et MCU. Voici un modèle de définition de partition de produit Linux/Android :

```text
#Flag ⽬前只有两个值，1 为分区需要下载，0 为不需要下载
#type ⽬前有 5 种值，0x1=Vendor 分区 0x2=IDBlock 分区 0x4=Kernel 分区 0x8=boot 分区 0x80000000 = 普通分区

#PartSize 和 PartOffset 字段的值都是以扇区为单位
[System]
FwVersion=16.12.23
# 如果 Nano=1, 则⽣成 nano 的 idblock
Nano=
# 如果 BLANK_GAP＝1, 则⽣成的 idblock 按每 2k 数据间隔 2k 空⽩保存
BLANK_GAP=1
#FILL_BYTE 表⽰分区尾部空⽩⽤什么数据填充，默认为 0
FILL_BYTE=
[IDBlock]
Flag=1
DDR_Bin=rk3399_DDR_800MHz_v1.17.bin
Loader_Bin=rk3399_miniloader_spi_nor_v1.14.bin
PartOffset=0x40
PartSize=0x780
[UserPart1]
Name=trust
Type=0x10
Flag=1
File=trust_1MB.img
PartOffset=0x800
PartSize=0x800
[UserPart2]
Name=uboot
Type=0x20
Flag=1
File=uboot_1MB.img
PartOffset=0x1000
PartSize=0x800
```

partition normale

Voici le modèle de produit RTOS. La spécification pour les bits [8,10] de Drapeau ne s'applique actuellement qu'aux produits RTOS de la source:

```text
#Flag:
#  bits filed:
#  [0]    : skip                  : 0 - disabled (default), 1 - enable
#  [2]    : no partition size     : 0 - diabled (default), 1 - enable
#  [8, 9] : property              : 0 - do not register (default), 1 - read only, 2 - write only, 3 - rw
#  [10]   : register type         : 0 - block partition (default), 1 - MTD partition
#type can suppot 32 partiton types,0x0:undefined 0x1:Vendor 0x2:IDBlock ,bit3:bit31 are available
#PartSize and PartOffset unit by sector
#Gpt_Enable 1:compact gpt,0:normal gpt
#Backup_Partition_Enable 0:no backup,1:backup
#Loader_Encrypt 0:no encrypt,1:rc4
#nano 1:generate idblock in nano format
[System]
FwVersion=1.0
Gpt_Enable=
Backup_Partition_Enable=
Nano=
Loader_Encrypt=
Chip=
Model=
[UserPart1]
Name=IDBlock
Type=0x2
PartOffset=0x80
PartSize=0x80
Flag=
File=../../Image/rk2108_loader.bin,../../Image/Boot2_Fake.bin
[UserPart2]
Name=rtthread
Type=0x8
PartOffset=0x100
PartSize=0xa00
Flag=
File=../../Image/rtthread.img
[UserPart3]
Name=root
Type=
PartOffset=0x1100
PartSize=0x6f00
Flag=0x305
File=../../Image/root.img
```

<!-- Chinese baseline PDF p.40 -->

#### 5.2.4 partitions ENV {#524-env-partitions}

ENV (Environment-Variables) est un mécanisme U-Boot pour la gestion et le transfert de données à l'échelle mondiale. Une table de hachage gère les données utilisateur comme entrées clés. Certaines plateformes RK stockent ENV en flash comme partition ENV, génèrent des informations de partition mtdparts à partir de lignes cmd et les enregistrent dans la table ENV, puis passent de SPL ou U-Boot au noyau.

### 5.3 outil de montage partition-table {#53-parameter-partition-table-editing-tool}

L'outil de modification de partition-table modifie les partitions définies dans le paramètre. La redimensionnement d'une partition ajuste également les décalages de toutes les partitions suivantes.

<!-- Chinese baseline PDF p.41 -->

![5.3 outil de partition-table de modification de paramètres: source originale en anglais, page 47](/docs/rockchip-storage-application/assets/en-p047-figure-01.webp)

*5.3 outil de partition-table de modification : source originale en anglais, page 47*

### 5.4 Protection contre l'écriture de partition {#54-partition-write-protection}

#### 5.4.1 Protection écrite pour les partitions de dispositifs de blocs {#541-write-protection-for-block-device-partitions}

EMMC et SD CARD sont des périphériques de bloc dans le noyau Linux. NAND FLASH est également un dispositif de blocage lors de l'utilisation de rknand ou rkflash. Les commandes suivantes configurent les propriétés d'accès à la partition. Exemple 1: faire la partition système en lecture seule:

```text
./busybox blockdev --setro /dev/block/by-name/system
```

Exemple 2: rendre le système lisible et écrivable:

```text
./busybox blockdev --setrw /dev/block/by-name/system
```

Remarque : configurer la partition avant de la monter. Si une partition est montée en écriture et qu'elle est ensuite modifiée en lecture seule, le système de fichiers signale des erreurs.

#### 5.4.2 Protection écrite pour les partitions MTD {#542-write-protection-for-mtd-partitions}

Les cloisons MTD sont normalement définies à l'aide de la ligne cmd. Ajouter ro au nom de la partition pour le marquer en lecture seule. Pour protéger une partition spécifique, modifiez mtdparts lorsque U-Boot passe cmdline au noyau. Exemple : changez la table de partition pour faire le démarrage en lecture seule :

<!-- Chinese baseline PDF p.42 -->

```text
mtdparts=rk29xxnand:0x00002000@0x00004000(uboot),0x00004000@0x00006000(boot)ro,...
```

<!-- Chinese baseline PDF p.43 -->

## 6. Programmation du firmware {#6-firmware-programming}

Il existe trois méthodes principales pour la programmation du firmware en production: mise à niveau USB, mise à jour carte SD et programmation avec un programmeur dédié.

### 6.1 Mise à jour USB {#61-usb-upgrade}

Les mises à jour USB utilisent deux protocoles : rockusb et fastboot. Ce document décrit seulement rockusb; pour fastboot, voir Rockchip-Developer-Guide-UBoot-nextdev-CN.

#### 6.1.1 Schéma de flux {#611-flow-diagram}

![6.1.1 Diagramme de flux: source originale en anglais, page 49](/docs/rockchip-storage-application/assets/en-p049-vector-01.webp)

*6.1.1 Diagramme de flux: source originale en anglais, page 49*

Rockusb AP: rockusb masquerom, rockusb minicharger et rockusb uboot. NVM : SPI NOR, SPI NAND, SLC NAND, EMMC, M/TLC NAND.

#### 6.1.2 Windows: RKDevOutil {#612-windows-rkdevtool}

Pour les mises en page GPT/RKPartition, le SDK AP fournit des outils de développement pour configurer et mettre à jour soit le firmware complet ou les partitions individuelles. Voir la documentation d'outil d'accompagnement pour plus de détails. Certaines fonctions utiles sont énumérées ci-dessous :

**1.** Lire la table de partition du périphérique : en mode mise à jour de chargeur, cliquez sur -Tableau de partition de l'appareil.

**2.** En mode MSC/MTP, cliquez sur -Switch pour entrer en mode Chargeur.

**3.** Dans les fonctions avancées, utilisez -Enter maskrom-O pour passer de Loader à maskrom.

**4.** En mode Chargeur ou masquerom, utilisez -Redémarrer le périphérique. Interface de l'outil & #160;:

<!-- Chinese baseline PDF p.44 -->

![6.1.2 Windows: RKDevOutil: source originale en anglais, page 50](/docs/rockchip-storage-application/assets/en-p050-figure-01.webp)

*6.1.2 Windows: RKDevOutil: source originale en anglais, page 50*

Fonctions avancées :

![6.1.2 Windows: RKDevOutil: source originale en anglais, page 50](/docs/rockchip-storage-application/assets/en-p050-figure-02.webp)

*6.1.2 Windows: RKDevOutil: source originale en anglais, page 50*

**1.** En mode maskrom, sélectionnez et téléchargez un chargeur pour exécuter en DDR.

**2.** Déballer update.img.

**3.** Lancer un script.

**4.** Lisez l'identifiant FLASH.

**5.** Lire l'information FLASH.

**6.** Lire l'information sur les puces.

**7.** Lire les fonctions étendues prises en charge par le chargeur.

**8.** Vérifier si l'appareil est prêt.

**9.** Redémarrer l'appareil.

**10.** Redémarrer dans maskrom, passant normalement de Loader à maskrom.

<!-- Chinese baseline PDF p.45 -->

**11.** écraser les données pour effacer le numéro de série. Cette opération peut endommager le firmware.

**12.** Exporter la structure de la BID dans l'en-tête Chargeur.

**13.** Effacer en utilisant l'adresse de départ et le nombre de secteurs des champs 16 et 17. La plage doit être alignée sur 4 MB; sinon, plus ou moins de données peuvent être effacées que prévu.

**14.** Exporter les informations de port série de chargeur dans le répertoire de sortie de l'outil.

**15.** Exporter une image firmware dans le répertoire de sortie d'outil en utilisant l'adresse de départ et le nombre de secteurs des champs 16 et 17.

**16.** Définir le secteur de départ.

**17.** Définir le nombre de secteurs sur lesquels il faut opérer.

**18.** Registre des outils.

#### 6.1.3 Windows: SocToolKit {#613-windows-soctoolkit}

Certains AP soutiennent le système d'information sur les partitions ENV open-source. La table de partition et les bootargs sont écrits à ENV et passés au noyau à travers cmdline. Des outils dédiés de conditionnement d'images et de mise à niveau sont fournis. Interface de l'outil & #160;:

![6.1.3 Windows: SocToolKit: source originale en anglais, page 51](/assets/localized/figures/en/e01de6ab5e53850621da.webp)

*6.1.3 Windows: SocToolKit: source originale en anglais, page 51*

#### 6.1.4 Linux: upgrade_tool {#614-linux-upgrade_tool}

L'outil Linux fournit des fonctions similaires à l'outil Android. Interface de l'outil & #160;:

<!-- Chinese baseline PDF p.46 -->

![6.1.4 Linux: upgrade_tool: source originale en anglais, page 52](/docs/rockchip-storage-application/assets/en-p052-figure-01.webp)

*6.1.4 Linux: upgrade_tool: source originale en anglais, page 52*

#### 6.1.5 Linux: SocToolKit {#615-linux-soctoolkit}

L'outil Linux fournit des fonctions similaires à l'outil Android.

#### 6.1.6 Outil de production {#616-production-tool}

L'outil de production prend en charge la programmation asynchrone de plusieurs appareils. Une fois que l'opération de mise à niveau est en cours, chaque périphérique connecté est mis à niveau indépendamment. Interface de l'outil & #160;:

<!-- Chinese baseline PDF p.47 -->

![6.1.6 Outil de production: source originale en anglais, page 53](/docs/rockchip-storage-application/assets/en-p053-figure-01.webp)

*6.1.6 Outil de production: source originale en anglais, page 53*

Chaque option de config.ini contient un commentaire détaillé. Options de configuration communes:

**1.** FW_BURN_EFUSE: écrire efuse pendant que le firmware de programmation permet un démarrage sécurisé. Ceci ne peut pas être activé si l'AP utilise OTP ou si le PCB n'a pas de contrôle d'alimentation EFUSE.

**2.** NOTRESET_AFTER_UPGRADE: ne redémarrez pas après mise à niveau. Ceci est nécessaire pour les produits qui ne doivent pas perdre de puissance lors de leur première mise à jour.

**3.** FORCE_DATA_BAND : changez la taille du paquet USB. Réduisez-le si SPI NOR USB transfère du temps.

**4.** SN_DLL_ON : écrire le numéro de série pendant la mise à niveau.

**5.** RB_CHECK_OFF : contrôle si les mises à niveau du firmware nécessitent une vérification de lecture. L'original décrit la fonction sans définir la polarité du drapeau ici.

### 6.2 Mise à jour de la carte SD {#62-sd-card-upgrade}

SD_Firmware_Tool écrit update.img sur une carte de mise à niveau SD. Insérez-le dans la fente et l'alimentation SD/TF : l'appareil commence à partir de SD, entre la récupération et met à niveau le stockage interne. Interface de l'outil & #160;:

<!-- Chinese baseline PDF p.48 -->

![6.2 Mise à jour de la carte SD : source originale en anglais, page 54](/docs/rockchip-storage-application/assets/en-p054-figure-01.webp)

*6.2 Mise à jour de la carte SD : source originale en anglais, page 54*

Fonctions de l'outil :

**1.** Essai PCBA : effectuer l'essai avant de l'améliorer.

**2.** Boot SD : créez une carte de démarrage contenant le firmware complet.

**3.** Restaurer le disque : supprimer le code de démarrage et restaurer la carte pour une utilisation standard de carte SD.

### 6.3 Mise à jour UART {#63-uart-upgrade}

Des mises à niveau UART sur les puces prises en charge sont disponibles dans les outils Linux, Windows et de production.

<!-- Chinese baseline PDF p.49 -->

![6.3 Mise à jour UART : source originale en anglais, page 55](/assets/localized/figures/en/436fcf823820db23b45b.webp)

*6.3 Mise à jour UART : source originale en anglais, page 55*

### 6.4 Programmation d'images EMMC {#64-emmc-image-programming}

SpiImageTools convertit update.img en image pour un programmeur dédié. Interface de l'outil & #160;:

![6.4 Programmation d'images EMMC: source originale en anglais, page 55](/assets/localized/figures/en/6f5fd99cacd62f14b8df.webp)

*6.4 Programmation d'images EMMC: source originale en anglais, page 55*

Configuration de l'outil :

**1.** Remplissage de zone blanche : sélectionnez 0x0 pour EMMC.

**2.** Ne pas sélectionner SPI FLASH.

**3.** Activer la réservation de zone de données. Pour créer une image pour le firmware GPT, le paramètre doit contenir DiskSIZE; voir la programmation de production de Rockchip Guide_v1.2. Paramètres du programmeur :

**1.** Ecrire data.bin sur la partition utilisateur EMMC.

**2.** Pour RK3188/RKPX3, écrivez boot0.bin à la fois pour le démarrage EMMC1 et pour le démarrage2.

<!-- Chinese baseline PDF p.50 -->

**3.** Activer le saut de données toutes zéros dans le programmeur.

**4.** Laissez toutes les valeurs de CSD à leur valeur par défaut.

**5.** Laisser les entrées EXTCSD non inscrites à leur valeur par défaut.

RK3188/RKPX3:

- EXT_CSD[167] = 0x1f (doit être réglé si le périphérique prend en charge).
- EXT_CSD[162] = 0x1 : activez la broche de réinitialisation.
- EXT_CSD[177] = 0x0 (par défaut).
- EXT_CSD[178] = 0x0 (par défaut).
- EXT_CSD[179] = 0x8: démarrage depuis le démarrage1.

Autres AP:

- EXT_CSD[167] = 0x1f (doit être configuré si pris en charge).
- EXT_CSD[162], EXT_CSD[177], EXT_CSD[178] et EXT_CSD[179] = 0x0 (par défaut).

### 6.5 Programmation d'images SLC NAND {#65-slc-nand-image-programming}

Voir la section correspondante de Rockchip_Developer_Guide_Linux_Nand_Flash_Open_Source_Solution_CN.pdf.

### 6.6 Programmation de l'image SPI NAND {#66-spi-nand-image-programming}

Voir la section correspondante de Rockchip_Developer_Guide_Linux_Nand_Flash_Open_Source_Solution_CN.pdf.

### 6.7 Programmation de l'image SPI NOR {#67-spi-nor-image-programming}

Voir la section correspondante de Rockchip_Developer_Guide_Linux_Nand_Flash_Open_Source_Solution_CN.pdf.

<!-- Chinese baseline PDF p.51 -->

## 7. Configuration du pilote logiciel de stockage {#7-storage-software-driver-configuration}

Rockchip fournit principalement les solutions de stockage suivantes:

| Solution | Principaux types de dispositifs pris en charge | Principaux systèmes de fichiers pris en charge | Méthodes de programmation |
| --- | --- | --- | --- |
| Solution eMMC | eMMC | FAT-EXT-SquashFS | Mise à jour USB, mise à jour carte SD |
| rknand solution | MLC-TLC Nand | FAT-EXT-SquashFS | Mise à jour USB, mise à jour carte SD |
| rkflash solution | SLC Nand ,SPI Nand | FAT-EXT-SquashFS | Mise à jour USB, mise à jour carte SD |
| rkflash solution (SPI NOR support) | IPV non plus | SquashFS ÓJFFS2 | Mise à niveau USB, mise à jour carte SD, programmeur |
| SLC Nand solution open-source | SLC Nand | UBIFS | Mise à niveau USB, mise à jour carte SD, programmeur |
| SPI Nand solution open-source | SPI Nand | UBIFS | Mise à niveau USB, mise à jour carte SD, programmeur |
| SPI Ni solution open-source | IPV non plus | SquashFS ÓJFFS2 | Mise à niveau USB, mise à jour carte SD, programmeur |

### 7.1 démarrage u {#71-u-boot}

Pour les détails U-Boot, voir les modules de pilote CH05 / Stockage dans Rockchip-Developer-Guide-UBoot-nextdev-CN.

### 7.2 noyau {#72-kernel}

Dans le noyau 4.4 et plus tôt, le support flash SPI open-source est incomplet. La solution flash open-source du noyau diffère de celle d'U-Boot.

<!-- Chinese baseline PDF p.52 -->

| Solution | Principaux types de dispositifs pris en charge | pilote de contrôleur hôte | Cadre Flash | Type d'appareil enregistré | Principaux systèmes de fichiers pris en charge | Méthodes de programmation |
| --- | --- | --- | --- | --- | --- | --- |
| rknand solution | MLC TLC Nand | pilotes/navires | pilotes/navires | Dispositif de blocage | FAT-EXT-SquashFS | Mise à jour USB, mise à jour carte SD |
| rkflash solution | SLC Nand , SPI Nand | pilotes/rkflash | pilotes/rkflash | Dispositif de blocage | FAT-EXT-SquashFS | Mise à jour USB, mise à jour carte SD |
| rkflash solution (SPI NOR support) | IPV non plus | pilotes/rkflash | pilotes/rkflash | Dispositif de bloc ou de MTD | SquashFS , JFFS2 | Mise à niveau USB, mise à jour carte SD, programmeur |
| SLC Nand solution open-source | SLC Nand | drivers/mtd/ nand/raw | drivers/mtd/ nand/raw | Mtd | UBIFS | Mise à niveau USB, mise à jour carte SD, programmeur |
| SPI Nand solution open-source | SPI Nand | pilotes/rkflash | pilotes/rkflash | Mtd | UBIFS | Mise à niveau USB, mise à jour carte SD, programmeur |
| SPI Ni solution open-source | IPV non plus | pilotes/rkflash | pilotes/rkflash | Dispositif de blocage MTD ou MTD | SquashFS , JFFS2 | Mise à niveau USB, mise à jour carte SD, programmeur |

#### 7.2.1 MLC NAND/TLC NAND: solution de rknand {#721-mlc-nandtlc-nand-rknand-solution}

Configuration :

```text
CONFIG_RK_NAND=y
```

Fichiers du pilote & #160;:

```text
./drivers/rk_nand/
```

<!-- Chinese baseline PDF p.53 -->

#### 7.2.2 NAND/SPI NAND/SPI NOR: solution rkflash {#722-slc-nandspi-nandspi-nor-rkflash-solution}

Voir Rockchip_Developer_Guide_Linux_Flash_Open_Source_Solution_CN.md.

#### 7.2.3 NAND/SPI NAND/SPI NOR: solution MTD open-source {#723-slc-nandspi-nandspi-nor-open-source-mtd-solution}

Voir Rockchip_Developer_Guide_Linux_Flash_Open_Source_Solution_CN.md.

### 7.3 Configuration de stockage iomux/clk et ordre de balayage à chaque étape {#73-storage-iomuxclk-configuration-and-scan-order-at-each-stage}

| Étape | Dispositif de stockage | configuration iomux | Configuration de l'horloge | Configuration du pilote |
| --- | --- | --- | --- | --- |
| masquerom | Scanner ni, spinand, emmc, sdcard | Configuré uniquement pour un appareil détecté avec succès | Configuration |  |
| spl | Priorité 1 (entaches prises en charge): dispositif détecté par maskrom. Priorité 2: scanner ni, spinand, emmc, sdcard. | 1. Non configuré (par défaut). 2. Complémenter la configuration requise. | Configuration dans le pilote | Configurer dts/defconfig pour le SDK spécifique |
| uboot | Priorité 1 (désactivée par défaut) : cible spécifiée par CONFIG_ROCKCHIP_BOOTDEV. Priorité 2 (entags pris en charge): dispositif détecté par maskrom. Priorité 3: scanner ni, spinand, emmc, sdcard. | Non configuré | Configuration dans le pilote | Configurer dts/defconfig pour le SDK spécifique |
| noyau | Scanner ni, spinand, emmc, sdcard |  |  | Configurer dts/defconfig pour le SDK spécifique |

### 7.4 Extension à deux étages {#74-dual-storage-extension}

Voir Rockchip_Developer_Guide_Dual_Storage_CN.md.

<!-- Chinese baseline PDF p.54 -->

## 8. OTA pour les solutions open-source {#8-ota-for-open-source-solutions}

Voir Rockchip_Developer_Guide_Linux_Flash_Open_Source_Solution_CN.md.

<!-- Chinese baseline PDF p.55 -->

## 9. Prise en charge du système de fichiers {#9-filesystem-support}

### 9.1 Système de fichiers UBIFS {#91-ubifs-filesystem}

Voir Rockchip_Developer_Guide_Linux_Flash_Open_Source_Solution_CN.md.

### 9.2 Prise en charge du système de fichiers JFFS2 {#92-jffs2-filesystem-support}

Voir Rockchip_Developer_Guide_Linux_Flash_Open_Source_Solution_CN.md.

<!-- Chinese baseline PDF p.56 -->

## 10. Utilisation du stockage des fournisseurs {#10-using-vendor-storage}

Le stockage des fournisseurs stocke de petites données non sécuritaires comme les numéros de série et les adresses MAC. Références:

- CEMSM: Rockchip_Application_Notes_VendorStorage.
- Flash utilisant rkflash: Rockchip_Application_Notes_VendorStorage.
- Flash en utilisant MTD: Rockchip_Developer_Guide_Linux_Flash_Open_Source_Solution_CN.pdf.

### 10.1 ID de stockage du fournisseur {#101-vendor-storage-id}

Un identifiant du fournisseur est large de 16 bits et identifie les données indépendamment de leur emplacement de stockage, comme un index ou un nom de fichier. Les ID 0–31 sont réservés aux fonctions SDK communes; les clients peuvent utiliser 32–65535. Les fonctions d'identification sont énumérées ci-dessous:

<!-- Chinese baseline PDF p.57 -->

| ID | Fonction |
| --- | --- |
| 0 | réservé |
| 1 | SN |
| 2 | WIFI MAC |
| 3 | MAC LAN |
| 4 | NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT2 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT |
| 5 | HDCP 1.4 HDMI |
| 6 | HDCP 1.4 DP |
| 7 | HDCP 2.X |
| 8 | DRM CLEY |
| 9 | Certume de JOYRE |
| 10 | PRINCIPAUX ATTENTEURS |
| 11 | CLÉS DE ROUTE DE JOYRE 0 |
| 12 | CLÉS DE ROUTE DE JOYRE 1 |
| 13 | CALIBRATION DES SENSEURS |
| 14 | RK réservé pour une utilisation future |
| 15 | IMEI |
| 16 | LAN_RGMII_DL |
| 17 – 31 | RK réservé pour une utilisation future |
| 32 - 65535 | Utilisation par les fournisseurs |

### 10.2 API de stockage des fournisseurs {#102-vendor-storage-api}

#### 10.2.1 API Uboot {#1021-uboot-api}

```text
int vendor_storage_init (void)
    function: Initialize vendor storage
    input: none
    return: 0, Initialize success
            other, Initialize fail
```

<!-- Chinese baseline PDF p.58 -->

```text
int vendor_storage_read (u32 id, void *pbuf, u32 size)
    function: read vendor storage by id
    input: id, item id; pbuf, data buffer; size, number byte to read.
    return: -1, read fail.
            other: number byte have read.
```

```text
int rk_vendor_write (u32 id, void *pbuf, u32 size)
    function: write vendor storage by id
    input: id, item id; pbuf: data buffer; size: number bytes to write.
    return: 0: write success
            other : write fail
```

#### 10.2.2 API du noyau {#1022-kernel-api}

Code source: kernel/drivers/soc/rockchip/rk_vendor_storage.c

Inclure l'en-tête : include/linux/soc/rockchip/rk_vendor_storage.h

```text
int vendor_storage_init (void)
    function: Initialize vendor storage
    input: none
    return:  0, Initialize success
            other, Initialize fail
```

```text
int vendor_storage_read (u32 id, void *pbuf, u32 size)
    function: read vendor storage by id
    input: id, item id; pbuf, data buffer; size, number byte to read.
    return: -1, read fail.
            other: number byte have read.
```

```text
int rk_vendor_write (u32 id, void *pbuf, u32 size)
    function: write vendor storage by id
    input: id, item id; pbuf: data buffer; size: number bytes to write.
    return: 0: write success
            other : write fail
```

#### 10.2.3 API utilisateur {#1023-user-api}

Une application utilisateur lit et écrit par l'intermédiaire de la société IOCTL. Code de référence:

```text
#include <fcntl.h>
#include <sys/ioctl.h>

#define VENDOR_REQ_TAG  0x56524551
#define VENDOR_READ_IO  _IOW ('v', 0x01, unsigned int)
#define VENDOR_WRITE_IO _IOW ('v', 0x02, unsigned int)
#define VENDOR_SN_ID        1
#define VENDOR_WIFI_MAC_ID  2
#define VENDOR_LAN_MAC_ID   3
#define VENDOR_BLUETOOTH_ID 4

struct rk_vendor_req {
    u32 tag;
    u16 id;
    u16 len;
    u8 data [1];
};

static void print_hex_data (uint8 *s, uint32 *buf, uint32 len)
{
    uint32 i, j, count;

    ERROR ("% s", s);
    for (i = 0; i < len; i += 4)
        ERROR ("% x % x % x % x", buf [i], buf [i + 1], buf [i + 2], buf [i + 3]);
}

int vendor_storage_read_test (void)
{
    u32 i;
    int ret, sys_fd;
    u8 p_buf [2048];/* malloc req buffer or used extern buffer */
    struct rk_vendor_req *req;

    req = (struct rk_vendor_req *) p_buf;
    sys_fd = open ("/dev/vendor_storage", O_RDWR, 0);
    if (sys_fd < 0){
        ERROR ("vendor_storage open fail\n");
        return -1;
    }

    req->tag = VENDOR_REQ_TAG;
    req->id = VENDOR_SN_ID;
    req->len = 512; /* max read length to read*/
    ret = ioctl (sys_fd, VENDOR_READ_IO, req);
    print_hex_data ("vendor read:", (uint32*) req, req->len + 8);
/* return req->len is the real data length stored in the NV-storage */
    if (ret){
        ERROR ("vendor read error\n");
        return -1;
    }

    return 0;
}

int vendor_storage_write_test (void)
{
    uint32 i;
    int ret, sys_fd;
    uint8 p_buf [2048]; /* malloc req buffer or used extern buffer */
    struct rk_vendor_req *req;

    req = (struct rk_vendor_req *) p_buf;
    sys_fd = open ("/dev/vendor_storage", O_RDWR, 0);
    if (sys_fd < 0){
        ERROR ("vendor_storage open fail\n");
        return -1;
    }

    req->tag = VENDOR_REQ_TAG;
    req->id = VENDOR_SN_ID;
    req->len = 32; /* data len */
    for (i = 0; i < 32; i++)
        req->data [i] = i;
    print_hex_data ("vendor write:", (uint32*) req, req->len + 8);
    ret = ioctl (sys_fd, VENDOR_WRITE_IO, req);
    if (ret){
        ERROR ("vendor write error\n");
        return -1;
    }

    return 0;
}
```

<!-- Chinese baseline PDF p.60 -->

#### 10.2.4 API d'outil PC {#1024-pc-tool-api}

L'outil PC fournit le code source d'un projet de référence C++ avec deux API lecture/écriture :

```text
int RK_ReadProvisioningData (int id, (PBYTE) pbuf, int size)
    function: read vendor storage by id
    input: id, item id; pbuf, data buffer; size, number byte to read.
    return: 0, read data okay.
            other: read fail.
```

```text
int  RK_WriteProvisioningData (int id, (PBYTE) pbuf, int size)
    function: write vendor storage by id
    input: id, item id; pbuf: data buffer; size: number bytes to write.
    return:  0: write success
            other : write fail
```

### 10.3 Notes d'utilisation {#103-usage-notes}

#### 10.3.1 Taille maximale des données d'un élément VENDEUR {#1031-maximum-data-size-of-one-vendor-item}

La partition NAND/EMMC Vendor a une taille totale de 64 KB; NOR utilise 4 KB. Les données sont stockées dans la structure du fournisseur.

<!-- Chinese baseline PDF p.61 -->

```text
struct vendor_info {
    struct vendor_hdr *hdr; //32byte
    struct vendor_item *item; //8byte * item
    u8 *data; //size = sum (item 1, item 2, ... item n)
    u32 *hash;
    u32 *version2;
};
```

Si un seul élément est écrit :

NAND/EMMC: un seul élément de données peut contenir 64*1024-32-8-4-4 = 65488 octets.

NOR: un seul élément de données peut contenir 4*1024-32-8-4-4 = 4048 octets.

#### 10.3.2 Support en double copie pour les données VENDOR {#1032-dual-copy-support-for-vendor-data}

Deux copies sont conservées par défaut :

- Si le pouvoir échoue lors de l'écriture de la première copie, la conservation des données anciennes est inévitable.
- Si le pouvoir échoue lors de l'écriture de la deuxième copie, la première copie est utilisée.

<!-- Chinese baseline PDF p.62 -->

## 11. Références de l'appendice {#11-appendix-references}

Liens de référence:

- http://www.linux-mtd.infradead.org/faq/ubi.html
- http://www.linux-mtd.infradead.org/faq/ubifs.html#L_lebsz_mismatch
- http://www.linux-mtd.infradead.org/faq/general.html

{% endraw %}
