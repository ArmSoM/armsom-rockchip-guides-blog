---
title: 'Rockchip TEE SDK: TrustZone, CA/TA et stockage sécurisé'
description: 'SDK pour puces à roche: TrustZone, CA/TA et stockage sécurisé — V1.16.1.'
translation_key: 143-rockchip-tee-sdk
slug: 143-rockchip-tee-sdk
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: production
products: []
tags:
- ArmSoM
- Rockchip
- TEE
- Zone de confiance
- OTP
excerpt: 'SDK pour puces à roche: TrustZone, CA/TA et stockage sécurisé — V1.16.1.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Contenu technique complet des originaux chinois/anglais V1.16.1 (64 pages). Cette référence de plate-forme ArmSoM nécessite de faire correspondre exactement les SoC, SDK/BSP, OP-TEE V1/V2, U-Boot, noyau et bibliothèques ; cela n'implique pas de prise en charge de tous les tableaux. Source Android, les exigences du pilote et du firmware sont conservées. Aucun test matériel ArmSoM n'a été effectué; les données de performance, les commandes et la sortie sont des exemples de fournisseurs.

> La programmation en OTP, les changements clés, le cycle de vie et les paramètres de sécurité peuvent être irréversibles ou empêcher l'accès au démarrage/données. Vérifier la puce et le logiciel correspondant, puis valider sur les appareils de test dédiés. Aucune opération de programmation, de verrouillage, de clé ou de configuration de sécurité n'a été exécutée. La source de l'aperçu d'Android et les menaces reflète son contexte historique, pas une revendication actuelle sur chaque appareil Android.

> Les différences de source nécessitant une vérification : (1) Pour rk_rsa_sign salt_len, chinois p50 dit -if absent; anglais p55 dit -if il est 0. Les deux spécifier la longueur du digest. Ces deux conditions sont différentes; les deux sont conservées et l'implémentation SDK réelle doit déterminer le comportement. (2) L'exemple de signature noms RK3588/Android12 en chinois, versus arm64/OP-TEE générique V2/Android12 en anglais. La plate-forme spécifique chinoise est conservée sans élargir l'applicabilité. (3) La section de retour en ligne de la FS de la REE chinoise appelle seulement le texte clair de stockage de la FS de la REE; l'anglais décrit également le stockage sécurisé comme du texte clair. Cet article suit le chinois et ne caractérise pas le stockage sécurisé comme un texte simple. (4) La prose de la clé de confiance dit key_ctl, le paquet d'installation est keyutils, et des exemples appellent keyctl; les noms de sources restent distingués. (5) La table crypto_aes indique AED dans l'original; cette orthographe source est marquée, pas une renommage API.

[ArmSoM Docs](https://docs.armsom.org/) · [OP-TEE](https://optee.readthedocs.io/) · [GlobalPlatform](https://globalplatform.org/)

## 1 Guide de lecture {#1-reading-guide}

Les étapes suivantes décrivent la structure du document et comment utiliser TEE sur les SoC Rockchip. Il peut être utilisé comme guide pour les développeurs.

1. Comprendre les bases de l'EEE, voir Introduction à la section TrustZone.

2. Confirmer les exigences et les fonctions de configuration Confirmer la version OP-TEE, voir la section Description de la version OP-TEE. Configuration de niveau de sécurité forte et faible, Voir Solution de la section des niveaux de sécurité forte ou faible. Clé de signature de l'AT, voir la section Signature de l'AT. Mécanisme de protection supplémentaire de TA, Voir TA intégré dans le stockage sécurisé, chiffrer TA, REE FS TA sections anti-repli. Test de stockage et de performance sécurisé, Voir section de stockage sécurisé. Description du PAO, voir la section description du PAO.

3. Mettre en place l'environnement TEE. Configurez le système de fichiers sécurisé comme décrit dans Secure Storage et Parameter.txt. Activer le firmware TEE tel que décrit dans le firmware TEE. Activer TEE en U-Boot comme décrit dans le pilote TEE en U-Boot, et activer TEE dans le noyau comme décrit dans le pilote TEE Linux Kernel.

4. Test CA/TA Confirmez le répertoire d'environnement et de projet, Voir la bibliothèque TEE, Environnement, Android, sections Linux. Comprendre la démo fournie par RK et la compiler, Voir la démo CA/TA, Android, sections Linux. Installer la bibliothèque et la démo CA TA, Voir Android, sections Linux. Tester la démo, Voir Android, sections Linux.

5. Élaborer des méthodes de débogage CA/TA Comprendre les méthodes de débogage CA/TA, voir la section Méthodes de débogage CA/TA. Se reporter à la démo et à l'API TA pour développer les méthodes de débogage CA/TA, voir la démo CA/TA, les sections Description de l'API TA.

## 2 Introduction à TrustZone {#2-introduction-to-trustzone}

### 2.1 Qu'est-ce que TrustZone {#21-what-is-trustzone}

La technologie ARM TrustZone est une méthode de sécurité à l'échelle du système pour un grand nombre d'applications sur des plateformes informatiques à haute performance, y compris le paiement sécurisé, la gestion des droits numériques (DRM), les services d'entreprise et les services en ligne. TrustZone Technology et Cortex TM- Un Processor est étroitement intégré et développé dans le système par le biais du bus AMBA-AXI et du bloc IP spécifique du système TrustZone. Cette approche système signifie que les périphériques tels que la mémoire sécurisée, les blocs de chiffrement, les claviers et les écrans peuvent être protégés contre les attaques logicielles. Les appareils développés conformément aux recommandations du programme TrustZone Ready et utilisant la technologie TrustZone fournissent une plateforme qui peut supporter un environnement d'exécution entièrement fiable (TEE) ainsi que des applications et des services de sécurité sensibles à la sécurité. Les derniers appareils tels que les téléphones intelligents et les tablettes offrent aux consommateurs une expérience de grande valeur basée sur un ensemble de services étendus. Les appareils mobiles sont devenus une plate-forme logicielle ouverte qui peut télécharger diverses applications à grande échelle à partir d'Internet. Ces applications sont généralement vérifiées par l'OEM de l'appareil pour assurer la qualité, mais toutes les fonctions ne peuvent pas être testées, et les attaquants créent constamment de plus en plus de code malveillant ciblant ces appareils. Parallèlement, la demande d'appareils mobiles pour des services importants augmente. De pouvoir payer, télécharger et regarder les derniers blockbusters d'Hollywood dans un certain temps à être en mesure de payer des factures et de gérer des comptes bancaires à distance par téléphone mobile, tout cela indique que de nouveaux modèles d'affaires ont commencé à émerger. Ces tendances de développement ont fait des téléphones mobiles susceptibles de devenir la prochaine cible d'attaque de logiciels de logiciels malveillants, chevaux de Troie, rootkits et d'autres virus. Cependant, en appliquant une technologie de sécurité avancée basée sur la technologie ARM TrustZone et en intégrant les éléments de manipulation SecurCoreTM Anti peut être utilisé pour développer des appareils qui peuvent fournir un environnement d'exploitation ouvert avec de riches fonctions et des solutions de sécurité puissantes. L'application de confiance adopte le SoC (exécution fiable environnement) basé sur la technologie TrustZone, qui est séparée du système d'exploitation principal pour empêcher les attaques logiciels/malwares. TrustZone peut être commuté en mode sécurisé pour fournir une isolation prise en charge par le matériel. Les applications fiables sont généralement containables, comme permettre aux applications de confiance de différentes sociétés de paiement de coexister sur un seul appareil. Le processeur prend en charge la technologie ARM TrustZone, qui est la fonction de base de tous les processeurs Cortex - A, et est introduit par l'extension de sécurité de l'architecture ARM. Ces extensions fournissent un modèle de programmeur cohérent entre les fournisseurs, les plateformes et les applications, tout en fournissant un environnement de sécurité réellement pris en charge par le matériel.

### 2.2 Architecture {#22-architecture}

#### 2.2.1 Architecture matérielle {#221-hardware-architecture}

L'architecture matérielle TrustZone est conçue pour fournir un cadre de sécurité qui permet aux appareils de résister aux nombreuses menaces spécifiques qu'ils vont rencontrer. La technologie TrustZone fournit une infrastructure qui permet aux concepteurs de SoC de choisir parmi un grand nombre de composants qui peuvent mettre en œuvre des fonctions spécifiques dans un environnement sécurisé, sans fournir une solution de sécurité fixe et immuable. L'objectif principal de l'architecture en matière de sécurité est de soutenir la construction d'un environnement programmable afin de prévenir des atteintes précises à la confidentialité et à l'intégrité des biens. Les plateformes dotées de ces fonctionnalités peuvent être utilisées pour construire une large gamme de solutions de sécurité, qui sont longues et laborieuses à construire en utilisant des méthodes traditionnelles.

![Figure 1: Source anglaise page 11](/docs/rockchip-tee-sdk/assets/en-p011-figure-01.webp)

* Figure 1: source anglaise page 11*

La sécurité du système peut être assurée en isolant toutes les ressources matérielles et logicielles de SoC afin qu'elles soient situées dans deux zones (une zone sécurisée pour les sous-systèmes de sécurité et une zone normale pour le stockage de tous les autres contenus). AMBA3 AXI support TrustZone TM , La logique matérielle dans la construction d'autobus peut garantir que les composants normaux de zone ne peuvent pas accéder aux ressources de zone de sécurité, construisant ainsi une forte frontière entre les deux zones. La conception de placer des ressources sensibles dans une zone sécurisée, ainsi que le fonctionnement fiable du logiciel dans un noyau de processeur sécurisé, garantissent que les actifs peuvent résister à de nombreuses attaques potentielles, y compris celles qui sont souvent difficiles à protéger (par exemple, en entrant des mots de passe à l'aide d'un clavier ou d'un écran tactile). En isolant les périphériques sensibles à la sécurité dans le matériel, les concepteurs peuvent limiter le nombre de sous-systèmes qui doivent passer l'évaluation de la sécurité, ce qui permet d'économiser les coûts lors de la soumission des équipements de certification de la sécurité. Le deuxième aspect de l'architecture matérielle TrustZone est l'extension mise en œuvre dans certains cœurs de processeurs ARM. Avec ces extensions supplémentaires, un seul noyau de processeur physique peut exécuter le code de manière sûre et efficace à partir de la zone normale et de la zone de sécurité de façon à obtenir une tranche de temps. De cette façon, un noyau de processeur de sécurité dédié n'est pas nécessaire, ce qui permet d'économiser la surface et l'énergie des puces, et permet à un logiciel de sécurité haute performance de fonctionner avec l'environnement d'exploitation régional général. Après avoir modifié le processeur virtuel en cours d'exécution, les deux processeurs virtuels effectuent la commutation de contexte à travers le nouveau mode processeur (appelé mode moniteur). Les mécanismes utilisés par le processeur physique pour entrer dans le mode moniteur depuis la zone normale sont étroitement contrôlés, et ces mécanismes sont toujours considérés comme des exceptions du logiciel de mode moniteur. Les éléments à surveiller peuvent être déclenchés par le logiciel exécutant des instructions spéciales (instructions d'appel de moniteur de sécurité (SMC)), ou par un sous-ensemble du mécanisme d'exception matérielle. IRQ, FIQ, données externes avorter et exceptions pré-démarrage externe peuvent être configurés pour changer le processeur en mode de surveillance. Le logiciel exécuté en mode moniteur est défini par l'implémentation, mais il enregistre généralement l'état de la zone actuelle et restaure l'état de la zone à laquelle il va passer. Il effectue ensuite l'opération retournée de l'exception pour reprendre le traitement dans la zone restaurée. Le dernier aspect de l'architecture matérielle TrustZone est l'infrastructure de débogage sensée à la sécurité, qui peut contrôler l'accès au débogage de zone de sécurité sans affaiblir la visualisation de débogage des zones communes.

#### 2.2.2 Architecture logicielle {#222-software-architecture}

![Figure 2: Source anglaise page 12](/docs/rockchip-tee-sdk/assets/en-p012-figure-01.webp)

* Figure 2: Source anglaise page 12*

La mise en place de zones de sécurité dans le matériel SoC exige que certains logiciels de sécurité soient utilisés et que des biens sensibles y soient stockés. Il peut y avoir beaucoup d'architectures logicielles qui peuvent être mises en œuvre par la pile de logiciel de zone de sécurité sur le noyau du processeur qui prend en charge TrustZone. L'architecture logicielle la plus avancée est le système d'exploitation dédié à la zone de sécurité; La plus simple est la base de code synchronisée placée dans la zone de sécurité. Il y a beaucoup d'options intermédiaires entre ces deux architectures extrêmes. Un noyau de sécurité dédié peut être un design complexe mais puissant. Il peut simuler l'exécution simultanée de multiples applications de zone de sécurité indépendante, le téléchargement d'exécution de nouvelles applications de sécurité et les tâches de zone de sécurité qui sont totalement indépendantes de l'environnement général de zone. Ces conceptions sont très similaires à la pile logicielle que vous verrez dans le SoC, qui utilise deux processeurs physiques distincts dans une configuration multiprocessus asymétrique (AMP). Le logiciel qui fonctionne sur chaque processeur virtuel est un système d'exploitation indépendant, et chaque région utilise des interruptions matérielles pour prévenir la région en cours d'exécution et obtenir le temps du processeur. Une conception étroitement intégrée utilisant des protocoles de communication qui associent les tâches de zone sécurisée aux menaces normales qui les demandent peut offrir de nombreux avantages des conceptions multiprocesseurs symétriques (SMP). Par exemple, dans ces conceptions, une application de zone de sécurité peut hériter de la priorité des tâches communes de zone qu'elle prend en charge. Cela entraînera une certaine forme de réponse en temps réel à l'application multimédia. L'extension de sécurité est un composant ouvert de l'architecture ARM, de sorte que tout développeur peut créer un environnement logiciel de zone de sécurité personnalisé pour répondre à ses exigences.

#### 2.2.3 TrustZone et TEE {#223-trustzone-and-tee}

Les applications telles que le paiement, les services bancaires en ligne, la protection du contenu et l'authentification des entreprises peuvent améliorer leur intégrité, leur fonctionnalité et leur expérience utilisateur en tirant parti de trois éléments clés fournis par les dispositifs améliorés de la technologie TrustZone :

1. Logiciel environnement d'exécution sécurisé pour empêcher les attaques de logiciels malveillants à partir de systèmes d'exploitation riches

2. La base de confiance matérielle peut vérifier l'intégrité des données et des applications dans le champ d'exploitation riche pour s'assurer que l'environnement de sécurité n'est pas endommagé

3. Accès aux périphériques de sécurité à la demande, tels que la mémoire, le clavier/écran tactile et même le moniteur L'appareil basé sur la technologie ARM TrustZone est combiné avec des API ouvertes pour fournir un environnement d'exécution fiable (TEE). Les développeurs ont besoin d'un nouveau type de logiciel pour atteindre ses fonctions et sa cohérence : ce logiciel est une application de confiance. Une application de confiance typique peut contenir une partie du code à la fois dans la zone normale et dans la zone de sécurité, par exemple, la manipulation et le stockage critiques. TEE offre également une isolation par rapport à d'autres applications de confiance, permettant à plusieurs services de confiance de coexister.

La normalisation de l'API TEE (gérée par GlobalPlatform) permettra aux fournisseurs de services, aux opérateurs et aux OEM de commercialiser des applications et des services de confiance interopérables. La technologie ARM TrustZone n'exige pas de matériel de sécurité distinct pour vérifier l'intégrité des appareils ou des utilisateurs. Il le fait en fournissant une véritable racine de confiance matérielle dans le jeu de puces du combiné principal. Afin d'assurer l'intégrité de l'application, TrustZone fournit également un environnement d'exécution sécurisé (c.-à-d. environnement d'exécution de confiance (TEE)), dans lequel seules les applications de confiance peuvent fonctionner, afin d'éviter les attaques sous forme de pirates/virus/malware. Le matériel TrustZone assure l'isolement entre les médias d'attaque de logiciels et les TEE. L'isolation matérielle peut être étendue pour protéger l'entrée et la sortie des données des périphériques physiques (y compris l'écran clavier/touch, etc.). Grâce à ces fonctions clés, le chipset utilisant la technologie TrustZone offre de nombreuses possibilités de redéfinir les services auxquels les utilisateurs peuvent accéder (plus et mieux), comment accéder aux services (plus rapidement et plus facilement) et où accéder aux services (en tout temps, n'importe où). Sur la plupart des appareils Android, le chargeur de démarrage Android ne vérifie pas l'authenticité du noyau de l'appareil. Les utilisateurs qui veulent contrôler leurs appareils peuvent installer le noyau d'Android fissuré pour enraciner leurs appareils. Le noyau fissuré permet aux super utilisateurs d'accéder à tous les fichiers de données, applications et ressources. Une fois le noyau cassé, le service sera rejeté. Si le noyau contient des logiciels malveillants, la sécurité des données d'entreprise sera compromise. Secure Boot peut efficacement prévenir les problèmes ci-dessus. Secure Boot est un mécanisme de sécurité qui peut empêcher les chargeurs et les noyaux de démarrage non autorisés d'être chargés pendant le démarrage. Les images firmware (comme les systèmes d'exploitation et les composants du système) qui sont cryptées et signées par une autorité de confiance connue sont considérées comme des firmwares autorisés. Le composant de démarrage de sécurité peut former la première ligne de défense pour empêcher les logiciels malveillants d'attaquer le périphérique.

## 3 TEE Environnement {#3-tee-environment}

### 3.1 Description de la version OP-TEE {#31-op-tee-version-description}

Android 7.1 et plus haut SDK dans le support de plateforme Rockchip environnement TEE par défaut, environnement TEE n'est pas supporté par défaut dans les versions antérieures à Android 7.1 Linux SDK n'autorise pas l'environnement TEE par défaut, Mais vous pouvez vous référer aux chapitres suivants pour configurer manuellement l'environnement TEE. La solution TEE sur la plate-forme Rockchip est OP-TEE, et l'API TEE est conforme au standard GlobalPlatform. Actuellement, il y a deux versions d'OP-TEE fonctionnant sur la plate-forme rockchip, OP-TEE V1 et OP-TEE V2.

1. OP-TEE V1: RK312x, RK322x, RK3288, RK3328, RK322xh, RK3368, RK3399, RK3399Pro

2. OP-TEE V2: RK3326/PX30, RK3358, RK3308, RK1808, RV1109/RV1126, RK3566/RK3568, RK3588, RK3528, RK3562, RV1106 et les nouvelles plateformes suivantes Les fichiers de bibliothèque TEE, les fichiers TA et le firmware TEE diffèrent entre les deux versions, Sélectionnez les composants TEE selon la plateforme spécifique. Les plateformes qui ne sont pas énumérées dans la liste OP-TEE V1 peuvent être considérées comme des plateformes qui adoptent OP-TEE V2.

### 3.2 Parameter.txt {#32-parametertxt}

OP-TEE prend en charge plusieurs systèmes de fichiers de stockage sécurisés, comme décrit dans la section « Stockage sécurisé ». La partition de sécurité est l'une d'entre elles. Pour utiliser la partition de sécurité, il est nécessaire de confirmer que la partition est définie dans le fichier parameter.txt qui enregistre les informations de l'emplacement et de la taille de chaque image. La partition de sécurité peut être définie en ajoutant 0x00002000@0x000xxxxx(security) dans parameter.txt, 0x00002000 indique la taille de 4M, 0x000xxxxx indique l'adresse de départ, modifier en fonction de la parameter.txt réelle. La partition est généralement définie par défaut ; ajustez-la à la configuration réelle de parameter.txt.

### 3.3 firmware TEE {#33-tee-firmware}

Le firmware TEE est également appelé le firmware TEE binaire ou Secure OS ; sur les plateformes 64 bits, il s'appelle également BL32. Selon cette édition source, la source TEE Secure OS n'est pas ouverte par défaut. Le binaire TEE est situé sous `u-boot/tools/rk_tools/bin` ou `rkbin/bin`.

1. Le binaire TEE de la plate-forme ARMv7 est emballé dans trust.img par l'outil u-boot/tools/loaderimage , Le nom du binaire TEE est le suivant:

```text
<platform>_tee_[ta]_<version>.bin
such as: rkbin/bin/rk35/rk3506_tee_v1.26.bin
such as: rkbin/bin/rk35/rk3506_tee_ta_v1.00.bin
```

Le nom avec [ta] support de l'application TA de l'utilisateur, le nom sans [ta] ne supporte pas l'application TA de l'utilisateur. Pendant la compilation U-Boot,TOS.ini est utilisé par défaut pour le paquet firmware, Si config a défini CONFIG_TRUST_INI, le firmware d'emballage utilisant les fichiers ini. Prenant RK3506 comme exemple, RK3506TOS.Ini est utilisé par défaut pour l'emballage firmware pendant la compilation. RK3506TOS.Ii pointe au firmware sans ta, donc RK3506 ne supporte pas l'exécution de l'utilisation TA par défaut. Si les développeurs doivent exécuter l'utilisation TA de l'utilisateur, ils doivent définir CONFIG_TRUST_INI (RK3506TOS_TA.ini) dans la configuration, ce qui pointe au firmware avec ta. La solution de démarrage rapide RK3506 par défaut pour exécuter TEE mais pas U-Boot, U-Boot ne peut pas automatiquement réserver la mémoire sécurisée pour TEE, donc lors de l'utilisation du firmware avec ta, il est nécessaire d'ajouter la configuration suivante sous le noeud reserved_memory dans le fichier Kernel dts, afin de réserver la mémoire sécurisée pour TEE.

```text
trust@1 {
    reg = <0x3c00000 0x140000>;
};
```

Pour les autres plateformes, U-Boot réserve automatiquement une mémoire sécurisée pour TEE, sans avoir besoin de configuration supplémentaire de Kernel dts.

2. Sur les plateformes ARMv8, `u-boot/tools/trust_merger` offre des paquets BL31/BL32 et d'autres binaires dans `trust.img`. Les binaires TEE utilisent les noms suivants:

```text
<platform>_bl32_<version>.bin
such as: rkbin/bin/rk35/rk3588_bl32_v1.18.bin
```

3. Si [BL32_OPTION] SEC=0 dans rkbin/RKTRUST/.ini, Il doit être modifié à SEC=1, sinon trust.img ne contiendra pas Secure OS et ne pourra pas exécuter les services TEE.

4. RK3566/RK3568, RK3588, RK3528, RK3562, RV1106 et les nouvelles plateformes suivantes emballeront le binaire TEE dans uboot.img sans générer de micrologiciel trust.img. L'impression suivante indique que le micrologiciel OPEE V1 de plate-forme TEE a été exécuté.

```text
INF [0x0] TEE-CORE:init_primary_helper:337: Initializing (1.1.0-278-gef70f120a #9 Fri Sep 17
09:39:24 UTC 2021 aarch64)
INF [0x0] TEE-CORE:init_primary_helper:338: Release version: 1.2
INF [0x0] TEE-CORE:init_teecore:83: teecore inits done
INFO:    BL31: Preparing for EL3 exit to normal world
INFO:    Entry point address = 0x200000
INFO:    SPSR = 0x3c9
```

L'impression suivante indique que le firmware OPEE V2 plate-forme TEE a été exécuté.

```text
I/TC: OP-TEE version: 3.13.0-897-g5813e173a
I/TC: OP-TEE memory: TEEOS 0x200000 TA 0xc00000 SHM 0x200000
I/TC: Primary CPU initializing
I/TC: Primary CPU switching to normal world boot
INFO:    BL31: Preparing for EL3 exit to normal world
INFO:    Entry point address = 0x200000
INFO:    SPSR = 0x3c9
```

### 3.4 pilote TEE en U-Boot {#34-tee-driver-in-u-boot}

Actuellement, certaines opérations sûres doivent être effectuées au niveau U-Boot.Par exemple, OP-TEE doit être utilisé pour lire des données sécurisées.Le code OP-TEE Client est implémenté en U-Boot, U-Boot peut communiquer avec OP-TEE via cette interface. OP-TEE Client driver is under lib/optee_client, API conforme aux spécifications GP.

#### 3.4.1 Définition de macro {#341-macro-definition}

CONFIG_OPTEE_CLIENT , OP-TEE fonction config principal. CONFIG_OPTEE_V1 , défini par la plate-forme OP-TEE V1. CONFIG_OPTEE_V2 , défini par la plate-forme OP-TEE V2. CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION , La zone de stockage sécurisée sera sélectionnée selon le matériel si cette macro n'est pas activée, utiliser rpmb si l'appareil utilise EMMC, utiliser la partition de sécurité si l'appareil utilise NAND. Après l'activation de la macro, les données sont stockées dans la partition de sécurité, Pas stocker dans rpmb . La portée de cette macro est l'étape U-Boot, Il n'affecte pas le noyau et UserSpace. RPMB a plus de sécurité et de stabilité que la partition de sécurité, mais moins de commodité que la partition de sécurité. Si l'appareil est remplacé par un autre EMMC de périphérique à cet appareil, ou si le processeur est remplacé, il suffit d'utiliser l'outil de gravure pour effacer le flash et rebrûler le firmware lors de l'utilisation des partitions de sécurité, l'outil de gravure ne peut pas effacer les données rpmb et le firmware spécial est nécessaire pour effacer les données rpmb lors de l'utilisation de rpmb. Veuillez peser la commodité et la sécurité de l'activation de cette macro. Certaines plateformes seront par défaut pour activer cette macro, Si vous avez des exigences de haute sécurité, vous pouvez supprimer cette macro vous-même.

#### 3.4.2 Mémoire partagée {#342-shared-memory}

Lorsque U-Boot communique avec OP-TEE, les données doivent être stockées dans la mémoire partagée, Vous pouvez utiliser le TEEC_AllocateSharedMemory() pour demander la mémoire partagée, la taille de la mémoire partagée de chaque plate-forme est différente, et il est recommandé qu'il ne dépasse pas 1M, Si elle dépasse, il est recommandé de diviser les données et de les transférer pour de nombreuses fois, Release shared memory by call TEEC_ReleaseSharedMemory() .

#### 3.4.3 Essai de stockage sécurisé {#343-secure-storage-test}

##### 3.4.3.1 Méthode d ' essai {#3431-test-method}

Suivez les étapes ci-dessous pour effectuer le test de stockage sécurisé. Ce cas de test testera la fonction de lecture/écriture du stockage sécurisé, Le cas de test vérifiera automatiquement le matériel, le rpmb et la partition de sécurité seront testés lorsque le matériel utilise emmc, Seule la partition de sécurité sera testée lorsque le matériel utilise nand. Il est nécessaire de confirmer que l'U-Boot a activé CONFIG_SUPPORT_EMMC_RPMB lorsque le matériel utilise emmc.

1. Saisissez la ligne de commande U-Boot : Port série de périphériques se connectant à PC, appuyez sur ctrl+c dans PC, Appareil de démarrage, Il s'arrêtera à uboot.

2. Exécuter : La commande suivante démarre le test.

```text
=> mmc testsecurestorage
```

##### 3.4.3.2 Dépannage {#3432-troubleshooting}

```text
"TEEC: Could not find device"
```

Le dispositif emmc ou nand n'est pas trouvé. Veuillez vérifier le pilote dans le U-Boot ou le matériel.

```text
"TEEC: Could not find security partition"
```

Lorsque la partition de sécurité est utilisée pour le stockage sécurisé, les données chiffrées seront stockées dans cette partition. Veuillez vérifier si la partition de sécurité est définie dans parameter.txt

```text
"TEEC: verify [%d] fail, cleanning ...."
```

Lorsque la partition de sécurité est utilisée pour le stockage sécurisé pour la première fois, ou que les données de la partition de sécurité sont illégalement altérées, la partition de sécurité sera complètement effacée.

```text
"TEEC: Not enough space available in secure storage !"
```

Il y a un espace de stockage sécurisé insuffisant. Vérifiez si les données stockées sont trop grandes, s'il y a trop de fichiers ou si une grande quantité de données stockées précédemment n'a pas été supprimée.

```text
INF [0x0] TEE-CORE:storage_read_obj:201: Warning! head data not find!
ERR [0x0] TEE-CORE:storage_read_obj:210: cpu or emmc was replaced!
```

Pendant le démarrage de U-Boot, les données clés seront stockées en appelant TEE, les données clés sont cryptées par TEE et stockées dans la partition de sécurité ou rpmb, Et la clé de chiffrement est liée au processeur; Si le processeur est remplacé, les données clés ne peuvent pas être déchiffrées normalement, ce qui entraîne une défaillance du démarrage de U-Boot; Si l'emmc est remplacé et utilisé avant, les anciennes données existent dans la partition de sécurité ou rpmb, Cette erreur se produira également ce qui causera un échec de U-Boot; La solution est de nettoyer les anciennes données dans la partition de sécurité ou rpmb, formater emmc directement si la partition de sécurité est utilisée, Si vous utilisez rpmb, vous devez contacter le support technique pour fournir un firmware spécial pour effacer les anciennes données dans rpmb.

```text
“optee check api revision fail”
```

La version U-Boot ne correspond pas à la version TEE, la version U-Boot est plus élevée que la version TEE, La solution est la suivante (choisir une) :

1. Remettre U-Boot à cf13b78438 (étiquette: android-10.0-mid-rkr9) puce de roche: spl: ajouter un indice de retournement avec otp.

2. Revenir sur le commit suivant : 396e3049bd ochchip : board : only map op-tee share memory as dcache enabled 7a349fdcbd lib: optee_client: add optee initialize flag 74eb602743 lib: optee_client: update to new optee msg for opteee v1 platform 102dfafc4a ochchip: board: map op-tee memory as dcache enabled Normalement, les versions d'Uboot et OP-TEE dans SDK sont appariées.

```text
"optee api revision mismatch with u-boot/kernel, panic"
```

Si le message apparaît lors du démarrage de U-Boot, les versions U-Boot et TEE ne correspondent pas et U-Boot est plus ancien que TEE. Mettre à niveau U-Boot vers `396e3049bd (tag: android-10.0-mid-rkr11, tag: android-10.0-mid-rkr10) rochchip: board: only map op-tee share memory as dcache enabled` ou une version ultérieure.

Si imprimé pendant le démarrage Android, mise à jour android/vendor/rockchip/commun à 8bc7bf97 (étiquette: android-10.0-mid-rkr10) vpu: librockit: ajouter Rockit MétadonnéesRetriever ou plus tard.

Si imprimé pendant le démarrage de Linux, mettre à jour linux/externe/security/bin vers f59085c optee_v1: lib: arm&amp;arm64: mettre à jour binaire et bibliothèque ou ultérieure. Les composants SDK libérés correspondent normalement.

#### 3.4.4 U-Boot Exécuter l'utilisateur TA {#344-u-boot-run-user-ta}

Certains développeurs doivent exécuter leur TA dans l'U-Boot, qui peut être mentionné dans ce chapitre.

1. Confirmez si la fonctionnalité est incluse. Sinon, veuillez mettre à jour le code U-Boot.

```text
436fc6d8486 lib: optee_clientApi: support load user ta for optee v1
4d4c5043204 lib: optee_clientApi: add user ta test demo
b122ee17db0 lib: optee_clientApi: support load user ta
deb4d4879d5 lib: optee_clientApi: support pack TA to image
```

2. Copier les fichiers TA vers u-boot/lib/optee_clientApi/userta, Ce répertoire supporte le stockage de plusieurs fichiers TA, et par défaut, les fichiers TA rktest sont déjà stockés pour les tests.

3. Exécutez la commande suivante pour emballer le fichier TA et générer le firmware userta.img.

```text
cd lib/optee_clientApi
./tabinary_to_img.py --tadir ./userta --out ./userta/userta.img
```

4. Modifier parameter.txt pour ajouter une nouvelle partition utilisateur, avec une taille de partition supérieure à la taille du firmware userta.img.

5. Utilisez l'outil de gravure pour graver parameter.txt et userta.img.

6. U-Boot peut appeler trusty_oem_user_ta_transfer et trusty_oem_user_ta_storage pour tester rktest ta. Le développeur peut se référer à ces deux fonctions et appeler leur propre TA.

### 3.5 Pilote TEE dans le noyau {#35-tee-driver-in-kernel}

Pilote du noyau TEE sous sécurité/optee_linuxdriver/ ou pilotes/tee/

#### 3.5.1 OP-TEE V1 {#351-op-tee-v1}

Le pilote des puces utilisant OP-TEE V1 est situé à security/optee_linuxdriver/, Tous sont activés par défaut. La méthode à activer est la suivante : Ajouter les configurations suivantes en configuration :

```text
CONFIG_TEE_SUPPORT=y
```

Actuellement, nous abandonnerons progressivement le pilote du noyau TEE de la plate-forme OP-TEE V1, OP-TEE V1 utilisera le pilote du noyau TEE de l'OP-TEE V2. Si version&gt;=v2.00 dans le nom de fichier binaire TEE dans le répertoire rkbin/bin, vous devez également activer le pilote du noyau TEE de l'OP-TEE V2. Android 10 et plus et Linux sorti après août 2020 utilisent le pilote du noyau TEE de l'OP-TEE V2 par défaut.

#### 3.5.2 OP-TEE V2 {#352-op-tee-v2}

Le pilote des puces utilisant OP-TEE V2 est situé à drivers/tee/, la méthode à activer est la suivante: Confirmez que les nœuds suivants ont été ajoutés au fichier dtsi de plate-forme:

```text
firmware {
    optee: optee {
        compatible = "linaro,optee-tz";
        method = "smc";
        #status = "disabled";
    };
};
```

Ce nœud est ajouté à toutes les plateformes par défaut, Cependant, certaines plateformes définiront l'état = "désactivé", il suffit de supprimer l'état = "désactivé" si vous voulez activer le pilote optee. Ajouter les deux configurations suivantes dans config :

```text
CONFIG_TEE=y
CONFIG_OPTEE=y
```

#### 3.5.3 Confirmer que le lecteur TEE est activé {#353-confirm-tee-drive-is-enabled}

Si le nœud /dev/opteearmtz00 apparaît, il indique que le pilote du noyau TEE de optee v1 est activé. Si le noeud /dev/tee0 et /dev/teeprip0 apparaît, il indique que le pilote du noyau TEE de optee v2 est activé.

### 3.6 Permettre la fonctionnalité clé de confiance {#36-enabling-the-trusted-key-feature}

La clé de confiance est un mécanisme de gestion sécurisé des clés fourni par le noyau Linux. Elle exploite un environnement d'exécution fiable (TPM ou TEE) pour protéger les clés, en veillant à ce que leur contenu ne soit jamais exposé dans la mémoire normale ou l'espace utilisateur.

#### 3.6.1 Aide clé de confiance pour le noyau {#361-enabling-kernel-trusted-key-support}

Ajoutez les configurations suivantes dans la configuration du noyau :

```text
CONFIG_TRUSTED_KEYS=y
CONFIG_TRUSTED_KEYS_TEE=y
```

#### 3.6.2 Clé de confiance habilitante dans le système d'exploitation OP-TEE {#362-enabling-trusted-key-in-op-tee-os}

1. Cette fonctionnalité nécessite que le support BL32 soit activé. Les plateformes de puces actuellement pris en charge et les versions BL32 sont les suivantes:

| Plateforme de puces | Version |
| --- | --- |
| RK3588 | >= rk3588_bl32_v1.21.bin |

2. Vérifiez que la fonctionnalité est activée. Si le moteur trusted_key dans TEE est actif, vous devriez voir les messages suivants :

```text
root@linaro-alip:/# dmesg | grep trusted
[    1.814593] Initialise system trusted keyrings
[    2.456306] Key type trusted registered
```

#### 3.6.3 Utilisation de la fonctionnalité {#363-using-the-feature}

Sur une plateforme Ubuntu, vous devez d'abord installer l'outil keyutils:

```text
sudo apt-get install keyutils
```

Tester l'ajout d'une clé avec les commandes suivantes :

```text
root@linaro-alip:/# keyctl add trusted test_key "new 32" @u
1028348999
root@linaro-alip:/#
root@linaro-alip:/# keyctl list @u
1 key in keyring:
1028348999: --alswrv     0     0 trusted: test_key
root@linaro-alip:/#
root@linaro-alip:/# keyctl unlink 1028348999 @u
root@linaro-alip:/#
```

### 3.7 Bibliothèque TEE {#37-tee-library}

Les composants d'environnement TEE Android sont dans le répertoire de projet Android fournisseur/rockchip/commun/sécurité ou matériel/rockchip/optee (y compris OP-TEE V1 et OP-TEE V2) : Sélectionnez les fichiers OP-TEE V1 ou V2 appropriés à la plateforme.

1. lib: Comprend le t-e-supplicant, libteec.so et la bibliothèque Keymaster/gatekeeper compilée à partir de plates-formes 32bit et 64bit.

2. ta: Stockez le fichier TA keymaster/gatekeeper compilé. Les composants d'environnement Linux TEE sont dans le répertoire de projet Linux external/security/bin (y compris OP-TEE V1 et OP-TEE V2) : Sélectionnez les fichiers OP-TEE V1 ou V2 appropriés à la plateforme.

1. lib: Contient des bibliothèques de te-upplicant, libteec.so et autres bibliothèques liées à CA construites pour les plateformes 32-bit et 64-bit.

2. ta: Stockez le fichier TA compilé.

## 4 Développement et essai CA/TA {#4-cata-development-and-test}

### 4.1 Environnement {#41-environment}

1. Si la compilation signale une erreur : Aucun module nommé Crypto.Signature , La raison est Python algorithme bibliothèque n'est pas installé sur l'ordinateur de développement, Exécutez la commande suivante :

```text
pip uninstall Crypto
pip uninstall pycrypto
pip install pycrypto
```

2. Si la compilation rapporte `ModuleNotFoundError: No module named 'Cryptodome'`, installez le paquet Python sur l'hôte de développement : `pip3 install [--user] pycryptodomex`.

### 4.2 Démo CA/TA {#42-cata-demo}

RK fournit une série de démonstration CA/TA, L'objectif est de: Fournir une référence pour les développeurs Directement utilisé pour tester l'environnement TEE Le code source de la démo CA/TA est dans le projet Android externe/rk_tee_user , Ou projet Linux externe/sécurité/rk_tee_user . La démo CA/TA contient "rktest" et "xtest", "xtest" est uniquement disponible dans le projet Android externe/rk_tee_user/v2 , "xtest" représente le code de test open-source d'OPTEE, y compris des éléments de test plus complets. En général, si on l'utilise pour tester l'environnement TEE ou pour élaborer des références, le « rktest » peut en principe répondre. Voici les fonctions de rktest.

Le nom CA de la démo rktest est "rktest", TA nommé -1db57234-dacd-462d-9bb1ae79de44e2a5.ta. ou -1db57234-dacd-462d-9bb1-ae79de44e2a5.ta.Lorsque vous exécutez le programme CA, vous devez saisir des paramètres pour sélectionner les fonctions correspondantes. Entrez le nom du programme CA+espace+tout caractère, Les paramètres disponibles seront invités. Les fonctions d'essai mises en œuvre par rktest sont indiquées dans le tableau suivant. Note : Le programme de test ne concerne que certaines fonctions couramment utilisées et ne couvre pas toutes les fonctions supportées par OPTEE.

| Paramètre | Fonction | Remarque |
| --- | --- | --- |
| transfer_data | Paramètres de transfert entre CA et TA |  |
| stockage | Stockage sécurisé des essais | Avant de tester, assurez-vous que les nœuds du noyau existent : `/dev/block/by-name/security` pour la partition de sécurité ; rpmb nécessite `/dev/block/mmcblk%u`, `/dev/block/mmcblk%urpmb` et `/sys/class/mmc_host/mmc%u/mmc%u:0001/cid`, où %u est 0, 1, ou 2. Liener tout noeud manquant au nœud correspondant. |
| storage_speed | Efficacité de stockage sécurisé |  |
| propriété | Récupération de biens |  |
| crypto_sha | Essai SHA |  |
| crypto_aes | Essai AED (orthographe dans la source chinoise) |  |
| crypto_rsa | cryptage/décryptage et signature/vérification de la RSA |  |
| secstor_ta | Embarquer TA dans un stockage sécurisé | Lire la section sur l'intégration de TA dans le stockage sécurisé et comprendre le mécanisme avant de tester. |
| otp_read | Lire OEM_S_OTP | Les tests OTP sont cachés par défaut. Activez-les avec la définition dans /host/rk_test/main.c. Consultez la section OTP pour les propriétés OTP. |
| otp_write | Écrire OEM_S_OTP |  |
| otp_size | Taille totale de OEM_S_OTP |  |
| otp_ns_read | Lire OEM_NS_OTP |  |
| otp_ns_write | Écrire OEM_NS_OTP |  |
| En outre, les | Récupération des données |  |
| socket | Communication de la prise de position entre l'AC et l'AT |  |

Exécutez le programme de test. La commande est la suivante :

```text
# rktest transfer_data
# rktest [command]
```

L'exécution réussie du programme CA incite PASS, et l'échec invite à l'échec.

### 4.3 Android {#43-android}

#### 4.3.1 Introduction du répertoire {#431-directory-introduction}

Environnement de développement CA/TA TEE localiser dans le répertoire de projet Android externe/rk_tee_user :

1. Android.mk: Décidez de l'outil de compilation et du fichier CA à compiler.

2. hôte : fichiers source CA.

3. ta: fichiers source TA.

4. export*: L'environnement sur lequel repose la compilation des TA.

#### 4.3.2 Compiler {#432-compile}

S'il n'y a que v1/ v2/ répertoires sous external/rk_tee_user , Il indique que la branche master a été fusionnée dans la branche de développement suivante, La branche master sera supprimée, Merge point est master branch 492f1cbf testapp: supporte la nouvelle OP-TEE MSG , Exécute la commande suivante pour commencer à compiler.

```text
#OP-TEE V1平台进⼊v1⽬录
cd external/rk_tee_user/v1
#OP-TEE V2平台进⼊v2⽬录
cd external/rk_tee_user/v2
rm -rf out/
./build.sh ta
mm
```

S'il n'y a pas de répertoires v1/ v2/ sous external/rk_tee_user , Il indique que deux branches sont encore utilisées, veuillez passer à la branche maître pour la plate-forme OP-TEE V1, s'il vous plaît passer à la branche de développement-next pour la plate-forme OP-TEE V2, Exécutez la commande suivante pour commencer à compiler.

```text
cd external/rk_tee_user/
rm -rf out/
./build.sh ta (git log包含“Android.mk: remove build ta from android”则执⾏，否则不执⾏)
mm
```

Le programme d'exécution sera obtenu après compilation réussie, Le programme d'exécution contient CA (application client, exécuté sur le monde normal) et TA (application fiable, exécuté sur le monde sécurisé) . CA est un fichier d'exécution Android, qui est généré dans le répertoire du projet Android hors après compilation. TA est un fichier avec le nom de fichier uuid.ta, généré dans l'un des répertoires rk_tee_user/ta, rk_tee_user/out/ta, rk_tee_user/v1/out/ta, rk_tee_user/v2/out/ta.

#### 4.3.3 Exécution {#433-run}

1. Saisissez le périphérique en utilisant adb shell

2. Installez les fichiers de bibliothèque TEE, CA et TA dans l'appareil. Pour Android 7 : pousser libteec.so dans /system/lib ou /system/lib64 ; pousser le fournisseur de tee et CA dans /system/bin ; créer /system/lib/optee_armtz répertoire, pousser TA dans /system/lib/optee_armtz. Pour Android 8 et suivants : pousser libteec.so dans le répertoire /vendor/lib ou /vendor/lib64 ; pousser le fournisseur de tee et CA dans /vendor/bin ; créer le répertoire /vendor/lib/optee_armtz, pousser TA dans /vendor/lib/optee_armtz. (Si le fournisseur de tee commence automatiquement après le démarrage, te-supplican et libteec.so n'ont plus besoin de pousser. Ces deux fichiers existent déjà dans le système; libteec.so et le fournisseur de tee devraient distinguer OP-TEE V1 de OP-TEE V2, Distinguisez entre 32-bit et 64-bit; Après avoir poussé, vérifiez si le fournisseur de tee et les programmes CA ont des permissions d'exécution. )

3. Si le fournisseur de tee n'est pas automatiquement exécuté lorsque la machine est activée, vous devez exécuter manuellement le fournisseur de tee en arrière-plan avec l'autorisation racine:

```text
# tee-supplicant &
```

Si l'impression tee_supp_rk_fs_init : non supportée , Cela signifie que la partition de sécurité n'est pas définie dans parameter.txt, veuillez consulter la section "parameter.txt" pour plus de détails, Si le développeur utilise uniquement le système de fichiers rpmb ou REE pour le stockage sécurisé, l'impression d'erreur peut être ignorée.

4. exécuter CA/TA, tester les fonctions TEE. rktest peut être utilisé pour tester directement les fonctions de base de TEE, exécuter:

```text
# rktest [command]
```

5. Si rktest fonctionne avec succès, alors l'environnement TEE est normal, le développement TEE est disponible. Veuillez vérifier le lecteur et les composants en cas d'erreur. Il peut également être causé par l'inadéquation entre la version rk_tee_user et la version TEE OS, Les relations de correspondance suivantes sont courantes : OP-TEE V1 : version &gt;= v2.00 du nom binaire TEE sous rkbin/bin répertoire, match 492f1cbf testapp: support new OP-TEE MSG version &lt; v2.00 du nom binaire TEE sous rkbin/bin répertoire, match e8d7215d Android.mk: support build in android R or match 466515ec ajouter des outils pour que l'utilisateur démissionne TA OP-TEE V2:

La sortie de démarrage TEE "OP-TEE version: 3.13.0" correspond à a566557 - v2: mise à jour pour suivre v3.13.0 de optee_test.

La sortie de démarrage TEE "OP-TEE version: 3.6.0" correspond à 1aa969e2 Android.mk: build de support dans android R.

La sortie de démarrage TEE "OP-TEE version: 3.3.0" correspond à aa0a0c00 Android.mk: supprimer build ta d'android.

La sortie série de démarrage TEE "OP-TEE version: 2.5.0" correspond à `1ec9913a add tools for user to resign TA`.

#### 4.3.4 Étape par étape {#434-step-by-step}

Voici un exemple de la plate-forme arm64 utilisant OP-TEE V2 sur Android 12

```text
//编译CA TA
cd /home1/xxxx/rk_android_12
source build/envsetup.sh
lunch rk3568_s-userdebug
cd /home1/xxxx/rk_android_12/external/rk_tee_user/v2
./build.sh ta
mm

//推送TEE库⽂件和CA TA到设备
adb root && adb remount
adb push Y:\rk_android_12\hardware\rockchip\optee\v2\arm64\libteec.so /vendor/lib64
adb push Y:\rk_android_12\hardware\rockchip\optee\v2\arm64\tee-supplicant /vendor/bin
adb push Y:\rk_android_12\out\target\product\rk3568_s\vendor\bin\rktest /vendor/bin
adb push Y:\rk_android_12\external\rk_tee_user\v2\out\ta\rk_test\1db57234-dacd-462d-9bb1-ae79de44e2a5.ta /vendor/lib/optee_armtz

//运⾏CA TA
# tee-supplicant &  //若tee-supplicant已经运⾏，可以忽略本步骤，安卓平台⼀般默认已经有运⾏
# rktest transfer_data
```

#### 4.3.5 Élaborer une AC/TA {#435-develop-cata}

Consultez les fichiers CA et TA Makefiles. Remplacer l'UUID dans le fichier d'en-tête par un UUID nouvellement généré; `uuidgen` peut le générer. L'en-tête `user_ta_header_defines.h` sous chaque répertoire TA inclut des tailles de tas et de piles : 32KB pour le tas (`TA_DATA_SIZE`) et 2KB pour la pile (`TA_STACK_SIZE`). Normalement, ces derniers ne devraient pas être modifiés. S'ils ne peuvent satisfaire aux exigences, augmentez-les au besoin, mais n'excèdez pas 1MB pour le tas ou 64KB pour la pile.

```text
#define TA_STACK_SIZE               (2 * 1024)
#define TA_DATA_SIZE                (32 * 1024)
```

### 4.4 Linux {#44-linux}

#### 4.4.1 Introduction du répertoire {#441-directory-introduction}

Environnement de développement TEE CA/TA localiser dans le répertoire de projet Linux externe/security/rk_tee_user :

1. build.sh: Compilez le script, veuillez consulter les notes du script pour les instructions de compilation.

2. Makefile: Décidez de l'outil de compilation et du fichier CA à compiler.

3. host: Contient les fichiers source CA et Makefile correspondant.

4. ta: fichiers source TA.

5. export*: L'environnement sur lequel repose la compilation des TA.

#### 4.4.2 Compiler {#442-compile}

S'il n'y a que v1/ v2/ répertoires sous external/security/rk_tee_user , Il indique que la branche master a été fusionnée dans la branche de développement-next, La branche master sera supprimée, Merge point est master branch 492f1cbf testapp: supporte la nouvelle OP-TEE MSG , Exécutez la commande suivante pour commencer à compiler.

```text
#OP-TEE V1平台进⼊v1⽬录
cd external/security/rk_tee_user/v1
#OP-TEE V2平台进⼊v2⽬录
cd external/security/rk_tee_user/v2
rm -rf out/
./build.sh 3232 （32位平台执⾏，CA 32bits，TA 32bits）
./build.sh 6432 （64位平台执⾏，CA 64bits，TA 32bits）
```

S'il n'y a pas de répertoires v1/ v2/ sous external/security/rk_tee_user , Il indique que deux branches sont encore utilisées, veuillez passer à la branche maître pour la plate-forme OP-TEE V1, s'il vous plaît passer à la branche de développement suivante pour la plate-forme OP-TEE V2, Exécutez la commande suivante pour commencer à compiler.

```text
cd external/security/rk_tee_user/
rm -rf out/
./build.sh 3232 （32位平台执⾏，CA 32bits，TA 32bits）
./build.sh 6432 （64位平台执⾏，CA 64bits，TA 32bits）
```

Le programme d'exécution sera obtenu après une compilation réussie, Le programme d'exécution contient CA (Client Application, exécuté sur un monde normal) et TA (Trust Application, exécuté sur un monde sécurisé) . CA est un fichier d'exécution Linux, qui est généré dans l'un des répertoires rk_tee_user/out, rk_tee_user/v1/out, rk_tee_user/v2/out. TA est un fichier avec le nom de fichier uuid.ta, généré dans l'un des répertoires rk_tee_user/ta, rk_tee_user/out/ta, rk_tee_user/v1/out/ta, rk_tee_user/v2/out/ta.

#### 4.4.3 Exécution {#443-run}

1. Entrez le périphérique en utilisant un shell adb.

2. Installez les fichiers de bibliothèque TEE, CA et TA dans le périphérique. Poussez libteec.so* dans /lib ou /lib64; poussez le fournisseur de tee et CA dans /usr/bin; créez le répertoire /lib/optee_armtz, poussez TA dans /lib/optee_armtz. (Si le fournisseur de tee commence automatiquement après le démarrage, le fournisseur de tee et libteec.so n'ont pas besoin de pousser à nouveau. Ces deux fichiers existent déjà dans le système; libteec.so et le fournisseur de tee doivent distinguer OP-TEE V1 de OP-TEE V2, Distinguisez entre 32 bits et 64 bits; Après poussage, vérifiez si les programmes de tee-fournisseur et CA ont des permissions d'exécution.)

3. D'autres étapes sont les mêmes que la plate-forme Android. Voir le chapitre "Android" ci-dessus.

#### 4.4.4 Étape par étape {#444-step-by-step}

Voici un exemple de la plateforme arm64 utilisant OP-TEE V2 sur Linux

```text
//编译CA TA
cd /home1/xxxx/rk_px30_linux/external/security/rk_tee_user/v2
rm -rf out/
./build.sh 6432

//设备上创建optee_armtz⽬录，⽤于存放TA⽂件
# mkdir -p /lib/optee_armtz

//推送TEE库⽂件和CA TA到设备
adb push Y:\rk_px30_linux\external\security\bin\optee_v2\lib\arm64\libteec.so /lib64
adb push Y:\rk_px30_linux\external\security\bin\optee_v2\lib\arm64\libteec.so.1 /lib64
adb push Y:\rk_px30_linux\external\security\bin\optee_v2\lib\arm64\tee-supplicant /usr/bin
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\rk_test\rktest /usr/bin
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\rk_test\1db57234-dacd-462d-9bb1-ae79de44e2a5.ta /lib/optee_armtz

//添加可执⾏权限
# chmod +x /usr/bin/tee-supplicant
# chmod +x /usr/bin/rktest

//运⾏CA TA
# tee-supplicant &  //若tee-supplicant已经运⾏，可以忽略本步骤
# rktest transfer_data
```

#### 4.4.5 Élaborer une AC/TA {#445-develop-cata}

Consultez les fichiers CA et TA Makefiles. Remplacer l'UUID dans le fichier d'en-tête par un UUID nouvellement généré; `uuidgen` peut le générer. L'en-tête `user_ta_header_defines.h` sous chaque répertoire TA inclut des tailles de tas et de piles : 32KB pour le tas (`TA_DATA_SIZE`) et 2KB pour la pile (`TA_STACK_SIZE`). Normalement, ces derniers ne devraient pas être modifiés. S'ils ne peuvent satisfaire aux exigences, augmentez-les au besoin, mais n'excèdez pas 1MB pour le tas ou 64KB pour la pile.

```text
#define TA_STACK_SIZE               (2 * 1024)
#define TA_DATA_SIZE                (32 * 1024)
```

### 4.5 rk_tee_service {#45-rk_tee_service}

#### 4.5.1 Introduction {#451-introduction}

rk_tee_service est un service de sécurité développé sur la base de TEE, qui fournit des fonctions de sécurité communes pour les développeurs. L'interface externe simple et claire facilite grandement l'utilisation des développeurs. rk_tee_service est essentiellement une application CA TA, Par conséquent, tester l'environnement TEE est normal avant d'utiliser rk_tee_service. Suivez la section Exécution et Tester l'environnement TEE avant d'utiliser rk_tee_service.

Les développeurs peuvent appeler directement rk_tee_service pour chiffrer et décrypter les données sensibles. Le chiffrement et le décryptage ont lieu du côté TA. La clé de chiffrement/décryptage est dérivée par TEE en utilisant la clé unique HUK à l'intérieur du matériel de l'appareil. Par conséquent, les clés de chiffrement et de décryptage de chaque appareil sont différentes, Copier les données sensibles de l'appareil A au périphérique B ne peut pas être déchiffré normalement pour s'assurer que les données sensibles ne seront pas volées. En raison de la taille de la mémoire partagée, il est recommandé que la taille des données chiffrées et décryptées en un seul temps ne dépasse pas 1M. Il est recommandé de chiffrer et de déchiffrer les données massives en plusieurs fois.

#### 4.5.2 Composante {#452-component}

Actuellement, il prend en charge la plate-forme Linux et Android (Android 12 et plus).

| Composante | Répertoire Android | Répertoire Linux |
| --- | --- | --- |
| librk_tee_service.so | matériel/puce à roche/optee/v2/arm matériel/puce à roche/optee/v2/arm64 | external/security/bin/optee_v2/lib/arm external/security/bin/optee_v2/lib/arm64 |
| rk_tee_service.h | matériel/puce à roche/optee/v2/inclus | externe/sécurité/bin/optee_v2/include |
| 4367fd45-4469-42a6-925d-3857b952704a.ta | matériel/puce à roche/optee/v2/ta | sécurité/bin/optee_v2/ta |

L'application Userspace peut appeler directement librk_tee_service.so, Paramètre de fonction, veuillez vous référer à rk_tee_service.h, Push 4367fd45-4469-42a6-925d-3857b952704a.ta dans /lib/optee_armtz pour la plate-forme Linux, Push 4367fd45-4469-42a6-925d-3857b952704a.ta dans /vendor/lib/optee_armtz pour la plate-forme Android.

#### 4.5.3 Démo {#453-demo}

```text
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "rk_tee_service.h"

int main(int argc, char *argv[])
{
    unsigned char plain[256];
    unsigned int plain_len;
    unsigned char cipher[256];
    unsigned int cipher_len;
    int res;

    memset((void *)plain, 0xab, sizeof(plain));
    cipher_len = 256;
    res = rk_encrypt_data(plain, sizeof(plain), cipher, &cipher_len);
    printf("res=0x%x cipher_len=%d\n", res, cipher_len);

    memset((void *)plain, 0, sizeof(plain));
    plain_len = 256;
    res = rk_decrypt_data(cipher, cipher_len, plain, &plain_len);
    printf("res=0x%x plain_len=%d\n", res, plain_len);

    return 0;
}
```

### 4.6 Essai xtest {#46-test-xtest}

Xtest est un code de test open-source pour OPTEE, qui comprend des éléments de test relativement complets. Les clients peuvent se référer à ce chapitre pour tester xtest. Voici un exemple de la plate-forme arm64 utilisant OP-TEE V2 sur Android 13:

```text
//编译CA TA
cd /home1/xxxx/rk_android_13
source build/envsetup.sh
lunch rk3568_t-userdebug
cd /home1/xxxx/rk_android_13/external/rk_tee_user/v2
./build.sh ta
mm

//设备上创建plugins⽬录
# mkdir -p /vendor/lib64/tee-supplicant/plugins/

//推送TEE库⽂件和CA TA到设备
adb root && adb remount
adb push Y:\rk_android_13\hardware\rockchip\optee\v2\arm64\libteec.so /vendor/lib64
adb push Y:\rk_android_13\hardware\rockchip\optee\v2\arm64\tee-supplicant /vendor/bin
adb push Y:\rk_android_13\out\target\product\rk3568_t\vendor\bin\xtest /vendor/bin
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\crypt\cb3e5ba0-adf1-11e0-998b-0002a5d5c51b.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\concurrent\e13010e0-2ae1-11e5-896a-0002a5d5c51b.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\create_fail_test\c3f6e2c0-3548-11e1-b86c-0800200c9a66.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\rpc_test\d17f73a0-36ef-11e1-984a-0002a5d5c51b.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\sims\e6a33ed4-562b-463a-bb7e-ff5e15a493c8.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\concurrent_large\5ce0c432-0ab0-40e5-a056-782ca0e6aba2.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\miss\528938ce-fc59-11e8-8eb2-f2801f1b9fd1.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\socket\873bcd08-c2c3-11e6-a937-d0bf9c45c61c.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\sims_keepalive\a4c04d50-f180-11e8-8eb2-f2801f1b9fd1.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\os_test\5b9e0e40-2636-11e1-ad9e-0002a5d5c51b.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\os_test_lib\ffd2bded-ab7d-4988-95ee-e4962fff7154.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\os_test_lib_dl\b3091a65-9751-4784-abf7-0298a7cc35ba.ta /vendor/lib/optee_armtz
//测试安全存储，security空间有限会导致测试失败，删除parameter.txt中security分区，
//uboot不要定义CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION，默认使⽤安卓⽂件系统可以测试通过
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\storage\b689f2a7-8adf-477a-9f99-32e90c0ad0a2.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\storage2\731e279e-aafb-4575-a771-38caa6f0cca6.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\storage_benchmark\f157cda0-550c-11e5-a6fa-0002a5d5c51b.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\supp_plugin\380231ac-fb99-47ad-a689-9e017eb6e78a.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\out\target\product\rk3568_t\vendor\lib64\tee-supplicant\plugins\f07bfc66-958c-4a15-99c0-260e4e7375dd.plugin.so /vendor/lib64/tee-supplicant/plugins/
adb push Y:\rk_android_13\hardware\rockchip\optee\v2\arm64\libckteec.so /vendor/lib64
adb push Y:\rk_android_13\external\rk_tee_user\v2\export-ta_arm32\ta\fd02c9da-306c-48c7-a49c-bbd827ae86ee.ta /vendor/lib/optee_armtz

//运⾏xtest
# tee-supplicant &  //若tee-supplicant已经运⾏，可以忽略本步骤，安卓平台⼀般默认已经有运⾏
# xtest
```

Voici un exemple de la plateforme arm64 utilisant OP-TEE V2 sur Linux:

```text
//编译CA TA
cd /home1/xxxx/rk_px30_linux/external/security/rk_tee_user/v2
rm -rf out/
./build.sh 6432

//设备上创建optee_armtz⽬录，⽤于存放TA⽂件
# mkdir -p /lib/optee_armtz
//设备上创建plugins⽬录
# mkdir -p /usr/lib/tee-supplicant/plugins/

//推送TEE库⽂件和CA TA到设备
adb push Y:\rk_px30_linux\external\security\bin\optee_v2\lib\arm64\libteec.so /lib64
adb push Y:\rk_px30_linux\external\security\bin\optee_v2\lib\arm64\libteec.so.1 /lib64
adb push Y:\rk_px30_linux\external\security\bin\optee_v2\lib\arm64\tee-supplicant /usr/bin
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\xtest\xtest /usr/bin
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\crypt\cb3e5ba0-adf1-11e0-998b-0002a5d5c51b.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\concurrent\e13010e0-2ae1-11e5-896a-0002a5d5c51b.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\create_fail_test\c3f6e2c0-3548-11e1-b86c-0800200c9a66.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\rpc_test\d17f73a0-36ef-11e1-984a-0002a5d5c51b.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\sims\e6a33ed4-562b-463a-bb7e-ff5e15a493c8.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\concurrent_large\5ce0c432-0ab0-40e5-a056-782ca0e6aba2.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\miss\528938ce-fc59-11e8-8eb2-f2801f1b9fd1.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\socket\873bcd08-c2c3-11e6-a937-d0bf9c45c61c.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\sims_keepalive\a4c04d50-f180-11e8-8eb2-f2801f1b9fd1.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\os_test\5b9e0e40-2636-11e1-ad9e-0002a5d5c51b.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\os_test_lib\ffd2bded-ab7d-4988-95ee-e4962fff7154.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\os_test_lib_dl\b3091a65-9751-4784-abf7-0298a7cc35ba.ta /lib/optee_armtz
//测试安全存储，security空间有限会导致测试失败，删除parameter.txt中security分区，
//uboot不要定义CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION，默认使⽤安卓⽂件系统可以测试通过
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\storage\b689f2a7-8adf-477a-9f99-32e90c0ad0a2.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\storage2\731e279e-aafb-4575-a771-38caa6f0cca6.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\storage_benchmark\f157cda0-550c-11e5-a6fa-0002a5d5c51b.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\supp_plugin\380231ac-fb99-47ad-a689-9e017eb6e78a.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\supp_plugin\f07bfc66-958c-4a15-99c0-260e4e7375dd.plugin /usr/lib/tee-supplicant/plugins/
adb push Y:\rk_px30_linux\external\security\bin\optee_v2\lib\arm64\libckteec.so.0 /lib64
adb push  Y:\rk_px30_linux\external\security\rk_tee_user\v2\export-ta_arm32\ta\fd02c9da-306c-48c7-a49c-bbd827ae86ee.ta /lib/optee_armtz

//添加可执⾏权限
# chmod +x /usr/bin/tee-supplicant
# chmod +x /usr/bin/xtest

//运⾏CA TA
# tee-supplicant &  //若tee-supplicant已经运⾏，可以忽略本步骤
# xtest
```

## 5 Signature de l'AT {#5-ta-signature}

### 5.1 Principe {#51-principle}

Lors de la compilation de TA, le script compilation utilisera automatiquement la clé dans le répertoire export-user_ta/keys ou export-ta_arm32/keys répertoire du projet rk_tee_user pour signer l'application TA. La clé est 2048 bits RSA clé au format pem. Enfin, le fichier TA au format .ta est généré. Il y a une clé publique RSA stockée dans le binaire TEE. Lorsque le TA est chargé et exécuté, le système d'exploitation TEE utilisera la clé publique pour vérifier la validité de la TA. Ce n'est qu'après la vérification que l'application TA peut fonctionner normalement.

### 5.2 Remplacer la clé publique {#52-replace-the-public-key}

Pour empêcher le développeur A de fonctionner sur le tableau du développeur B, il est recommandé de remplacer la clé publique. Les développeurs peuvent remplacer les clés publiques en binaire TEE par des outils dans le répertoire d'outils/d'outils de projet rk_tee_user. Linux :

```text
./change_puk  --teebin  <TEE binary>
```

Cette commande génère automatiquement une clé RSA de 2048 bits oemkey.pem dans le répertoire courant, et remplace la clé publique originale dans le binaire TEE par la clé publique dans cette clé.

```text
./change_puk  --teebin  <TEE binary> --key oemkey.pem
```

Remplacez la clé publique originale dans le binaire TEE par la clé publique spécifiée par le développeur. La longueur de la clé doit être 2048 bits. Windows: Ouvrez Windows_change_puk.exe et cliquez sur "Générer oemkey.pem" pour générer et enregistrer les clés. Sélectionnez la clé et le binaire TEE que vous venez de générer, et cliquez sur "Modifier la clé publique". (Depuis Windows_change_puk.exe invoque la bibliothèque tierce de BouncyCrypto.dll, assurez-vous que BouncyCastle.Crypto.dll est dans le même répertoire que Windows_change_puk.exe) Après le remplacement de la clé publique, le développeur doit utiliser le nouveau binaire TEE pour remplacer le binaire TEE original dans le répertoire rkbin/, recompiler l'U-Boot et graver le nouveau firmware trust.img. Une partie des plateformes n'a pas de trust.img parce que trust.img est emballé dans uboot.img , donc uboot.img est brûlé à la place.

Renommer la clé générée ou spécifiée à oem_privkey.pem, remplacer la clé dans rk_tee_user/export-user_ta/keys ou export-ta_arm32/keys, puis reconstruire CA/TA. Les charges de TA résultantes avec le binaire TEE nouvelle clé publique; les TA non signés avec la clé privée correcte sont rejetées.

### 5.3 Signature de l'AT Étape par étape {#53-ta-signature-step-by-step}

Cet exemple utilise la plate-forme RK3588 avec Android 12.

```text
cd /home1/xxxx/rk_android_12/external/rk_tee_user/v2/tools/change_puk_tool-release/change_puk_linux

chmod +x change_puk

./change_puk --teebin /home1/xxxx/rk_android_12/rkbin/bin/rk35/rk3588_bl32_v1.17.bin

cp oem_privkey.pem /home1/xxxx/rk_android_12/external/rk_tee_user/v2/export-ta_arm32/keys/

cp oem_privkey.pem /home1/xxxx/rk_android_12/external/rk_tee_user/v2/export-ta_arm64/keys/

//重新编译烧写uboot固件，重新编译CA TA应⽤
```

## 6 TA intégré dans un stockage sécurisé {#6-built-in-ta-into-secure-storage}

Dans les cas normaux, les fichiers TA sont stockés en texte clair dans un système de fichiers non sécurisé après le développement de TA. Certains OEM qui ont des exigences de sécurité élevées ne veulent pas que les fichiers TA soient exposés en texte clair. Pour répondre aux exigences de l'OEM, OP-TEE V2 prend en charge les fichiers TA intégrés pour sécuriser le stockage (OP-TEE V1 ne supporte pas cela).

### 6.1 Principe {#61-principle}

Le côté CA lit les fichiers TA dans le système de fichiers non sécurisé et envoie les données TA au système OP-TEE. Après avoir reçu les données TA, le système OP-TEE OS vérifie la validité de TA. Si TA est légal, il génère aléatoirement la clé de chiffrement TA et crypte les données TA avec la clé de chiffrement TA. Ensuite, les données TA et la clé de chiffrement TA sont stockées en toute sécurité (si la partition de sécurité est définie, elle est stockée dans la partition de sécurité; si elle n'est pas définie, elle est stockée dans le système de fichiers Android ou Linux). La clé utilisée pour le stockage sécurisé est dérivée de la clé unique du matériel, qui est différente pour chaque appareil. Enfin, le développeur doit supprimer les fichiers TA dans le système de fichiers non sécurisé pour empêcher l'exposition du TA en texte clair. Une fois l'étape ci-dessus terminée, l'AC peut appeler normalement l'application TA. Lorsque l'AC appelle le TA dans le stockage sécurisé, l'OP-TEE OS recherche le TA dans le stockage sécurisé selon l'uid entrant. Si l'AT est trouvée, le système OP-TEE OS déchiffre et charge l'AT; si l'AT n'est pas trouvée dans un stockage sécurisé, l'AT sera fouillé dans le système de fichiers non sécurisé.

### 6.2 Mise en œuvre des références {#62-reference-implementation}

Voici le code côté CA qui vous permet de lire le fichier TA et d'envoyer les données TA au système d'exploitation OP-TEE en utilisant la fonction install_ta.

```text
static void install_ta(void *buf, size_t blen)
{
    TEEC_Result res = TEEC_ERROR_GENERIC;
    uint32_t err_origin = 0;
    TEEC_UUID uuid = PTA_SECSTOR_TA_MGMT_UUID;
    TEEC_Operation op;
    TEEC_Context ctx = { };
    TEEC_Session sess = { };
    int i = 0;

    res = TEEC_InitializeContext(NULL, &ctx);
    if (res != TEEC_SUCCESS) {
        printf("TEEC_InitializeContext failed with code 0x%x\n", res);
        goto exit;
    }

    res = TEEC_OpenSession(&ctx, &sess, &uuid,
                   TEEC_LOGIN_PUBLIC, NULL, NULL, &err_origin);
    if (res != TEEC_SUCCESS) {
        printf("TEEC_Opensession failed with code 0x%x origin 0x%x\n",
               res, err_origin);
        goto exit;
    }

    memset(&op, 0, sizeof(op));
    op.paramTypes = TEEC_PARAM_TYPES(TEEC_MEMREF_TEMP_INPUT, TEEC_NONE,
                     TEEC_NONE, TEEC_NONE);
    op.params[0].tmpref.buffer = buf;
    op.params[0].tmpref.size = blen;

    res = TEEC_InvokeCommand(&sess, PTA_SECSTOR_TA_MGMT_BOOTSTRAP, &op,
                 &err_origin);
    if (res != TEEC_SUCCESS) {
        printf("TEEC_InvokeCommand failed with code 0x%x origin 0x%x\n",
               res, err_origin);
        goto exit;
    }
    printf("Installing TAs done\n");

exit:
    TEEC_CloseSession(&sess);
    TEEC_FinalizeContext(&ctx);

    return;
}
```

## 7 Chiffrer l'AT {#7-encrypt-ta}

Section du chapitre précédent TA intégrée pour sécuriser le stockage introduire une façon d'éviter d'exposer un fichier TA clair, mais le TA intégré prendra un espace de stockage sécurisé, Si les données de stockage sécurisées sont anormales, le TA intégré ne peut pas être utilisé, et la clé secrète de TA est générée aléatoirement, et non la clé de chiffrement propre aux développeurs, ce chapitre introduit un autre type de méthode de chiffrement de TA (le support OP-TEE V2 et OP-TEE V1 ne sont pas actuellement pris en charge).

### 7.1 Méthode de chiffrement de l'AT {#71-method-of-encrypting-ta}

Si le code source TA est disponible, activez `CFG_ENCRYPT_TA` dans `export-ta_arm32/mk/link.mk` et définissez `TA_ENC_KEY` sur votre propre clé de chiffrement. Avec cette macro activée, le script build signe et chiffre automatiquement le TA. Si seul le binaire TA est disponible, utilisez les outils sous `tools/` dans le projet rk_tee_user pour le chiffrer. Commande de chiffrer un TA en texte clair :

```text
python3 ta_encrypt_tool.py --key oem_privkey.pem --in 1db57234-dacd-462d-9bb1-ae79de44e2a5.ta --enc_key 'b64d239b1f3c7d3b06506229cd8ff7c8af2bb4db2168621ac62c84948468c4f4'
```

Commande de réencrypter le code TA :

```text
python3 ta_encrypt_tool.py --key oem_privkey.pem --in 1db57234-dacd-462d-9bb1-ae79de44e2a5.ta --ori_enc_key 'b64d239b1f3c7d3b06506229cd8ff7c8af2bb4db2168621ac62c84948468c4f4' --enc_key 'c74d239b1f3c7d3b06506229cd8ff7c8af2bb4db2168621ac62c84948468c4f4'
```

Description des paramètres de l'outil : --key Pointez vers le fichier de clé asymétrique privé de l'utilisateur utilisé pour signer TA. --in Point vers le fichier TA. --enc_key La clé symétrique privée de l'utilisateur utilisée pour chiffrer TA. --ori_enc_key La clé symétrique originale utilisée pour chiffrer TA.

### 7.2 Clé de chiffrement de gravure TA {#72-burn-ta-encryption-key}

Le développeur utilise l'outil RKDevInfoWriteTool (version pas moins de 1.2.8) dans le répertoire RKTools du projet SDK pour écrire la clé de chiffrement TA. Avant utilisation, le développeur doit créer un nouveau fichier clé, ouvrir le fichier au format hexadécimal, modifier la clé de chiffrement 32 octets du développeur dans le fichier, ouvrir l'outil RKDevInfoWriteTool, sélectionner "Clause de chiffrement TA", et cliquer sur le bouton pour sélectionner le fichier clé créé par le développeur. Après que l'appareil entre en mode LOADER, cliquez sur le bouton "Ecrire" ("写入") pour écrire la clé. La clé sera écrite sur le périphérique OTP (la zone OTP ne peut pas être changée une fois écrite, de sorte que la clé ne peut être écrite qu'une fois sur le périphérique). Pour empêcher la divulgation de la clé de chiffrement TA, l'outil ne supporte pas la lecture de la clé de chiffrements TA.

![Figure 3: Source anglaise page 37](/assets/localized/figures/en/52cfc6aaca203e9b3b39.webp)

*Figure 3: Source anglaise page 37*

### 7.3 Décrypter et exécuter le TA {#73-decrypt-and-run-the-ta}

L'utilisation de TA crypté et de TA en texte simple est exactement la même. OP-TEE OS reconnaîtra automatiquement que TA est crypté lors du chargement de TA, et OP-TEE OS lira automatiquement la clé de chiffrement TA dans OTP et décryptera et exécutera TA. Ce processus est automatiquement complété par OP-TEE OS.

### 7.4 Clé de chiffrement Soft TA {#74-soft-ta-encryption-key}

Si les développeurs ne veulent pas ajouter d'étapes supplémentaires pour graver la clé de chiffrement TA à l'OTP périphérique, ils peuvent utiliser la clé de chiffrement Soft TA, qui est une clé symétrique intégrée dans le binaire TEE. Si le développeur a brûlé la clé de chiffrement TA à l'OTP périphérique, le système OP-TEE OS priorise l'utilisation de la clé de chiffrement TA dans l'OTP pour déchiffrer et exécuter l'ATP, assurant une haute sécurité.

Si le développeur ne grave pas la clé de chiffrement TA sur le périphérique OTP, le système d'exploitation OP-TEE utilisera la clé de chiffrement Soft TA pour décrypter et exécuter le TA, ce qui entraînera une sécurité moindre. Les développeurs doivent utiliser des outils pour remplacer la clé de chiffrement Soft TA dans le binaire TEE. Les outils requis peuvent être trouvés dans le répertoire des outils/du projet rk_tee_user. Commande pour remplacer la clé de chiffrement Soft TA par défaut en binaire TEE :

```text
./change_ta_enc_key --teebin <TEE binary> --takey 'b64d239b1f3c7d3b06506229cd8ff7c8af2bb4db2168621ac62c84948468c4f4'
```

Description du paramètre de l'outil : --teebin Fournissez le chemin du firmware binaire TEE. --taky 32 octets clé privée pour les développeurs, qui doit être compatible avec la clé utilisée pour chiffrer TA.

## 8 REE FS TA anti-retour {#8-ree-fs-ta-anti-rollback}

Comme décrit dans TA intégré dans Secure Storage, OP-TEE V2 prend en charge les TA en texte clair dans les FS et les TA non sécurisés de REE dans Secure Storage. Pour un TA en texte clair dans REE FS, OP-TEE V2 prend en charge l'anti-retour pour empêcher que sa version soit dégradée de l'environnement REE non sécurisé.

### 8.1 Utilisation anti-retour TA {#81-ta-anti-rollback-usage}

La fonction anti-rollback TA de REE FS est toujours activée. Les développeurs peuvent utiliser la fonction anti-rollback en définissant le numéro de version TA dans le Makefile. Si CFG_TA_VERSION n'est jamais défini dans le Makefile de TA, le système reconnaît le numéro de version TA comme 0 et permet à TA avec le même numéro de version à exécuter. Si le Makefile de TA définit que le CFG_TA_VERSION actuel est supérieur à 0, comme le montre l'exemple suivant, le retour de la version TA est évité.

```text
# unsigned integer format
CFG_TA_VERSION=1
```

## 9 Solution de niveaux de sécurité forts ou faibles en option {#9-solution-of-optional-strong-or-weak-security-levels}

### 9.1 Portée {#91-scope}

La solution s'applique à : RK3588, RK3528, RK3562 et les nouvelles plateformes suivantes.

### 9.2 Notes {#92-notes}

Avant d'utiliser cette solution, vous devez être au courant de ce qui suit. Avant de télécharger le firmware pour la première fois, confirmez que les éléments de configuration d'uboot CONFIG_OPTEE_SECURITY_LEVEL configurés selon les besoins. Il ne supporte la configuration qu'une seule fois et ne peut être modifié plus tard. Le SDK est le niveau de sécurité 0 par défaut. Si le firmware leve0 a déjà été brûlé par le tableau de développement, il se peut que le firmware leve1 ou le firmware de niveau 2 ne démarre pas correctement. Il est donc recommandé de tester avec un nouveau dispositif après avoir modifié le CONFIG_OPTEE_SECURITY_LEVEL . Si vous utilisez la solution de sécurité forte 1, premier programme OEM HUK en utilisant RKDevInfoWriteTool V1.3.5 ou ultérieur.

### 9.3 Description de la solution {#93-solution-description}

La solution prend en charge la configuration du niveau de sécurité d'OP-TEE par le développeur, et la force de protection de eMMC/Secure Storage est différente pour chaque niveau de sécurité.

| Régime de sécurité | Descriptif | CONFIG_OPTEE_SECURITY_LEVEL (U-Boot) |
| --- | --- | --- |
| Sécurité forte 2 | Le contrôleur est fortement lié aux données eMMC/sécurisé-stockage. Le remplacement du contrôleur nécessite également le remplacement de eMMC et l'effacement d'autres données sécurisées-stockage. | 2 |
| Sécurité forte 1 | Le contrôleur est faiblement lié aux données eMMC/secure-stockage. Les clés de protection proviennent du HUK OEM défini par le développeur. Après le remplacement du contrôleur, le eMMC existant et les données restent utilisables si le même HUK OEM est programmé. | 1 |
| Faible sécurité | Le contrôleur n'est pas lié aux données eMMC/secure-stockage. Après les avoir remplacées, les données eMMC existantes et d'autres données secure-stockage restent utilisables. | 0 ou non configuré |

La différence entre les niveaux de sécurité ci-dessus est due à la différence entre eMMC et les clés liées au stockage sécurisé. Les clés relatives à cette solution sont décrites ci-dessous. HUK: pour dériver la clé RPMB, la clé de stockage sécurisée et d'autres clés. Différents HUK pour différents niveaux de sécurité. Voir les chiffres ci-dessous pour plus de détails. Hard HUK est dérivé de la clé racine de périphérique. Clé unique dans les puces. La clé racine de l'appareil a été brûlée dans un OTP sécurisé lorsque la puce est fabriquée. OEM HUK est défini par développeur et brûlé en OTP sécurisé par développeur. Soft HUK est défini par Rockchip et toutes les puces ont le même HUK souple. Il est stocké dans le firmware. Clé RPMB : la clé de protection de stockage de la puce eMMC. Clé de stockage sécurisée : la clé pour un stockage sécurisé. Autre clé: autres clés utilisées dans OP-TEE.

```text
强安全⽅案2

                                  /------> RPMB Key
Device Root Key ---> Hard HUK ------> Secure Storage Key
                                  \------> Other Key
强安全⽅案1

Device Root Key ---> Hard HUK ------> Other Key

                      /------> RPMB Key
OEM HUK --------------
                      \------> Secure Storage Key

弱安全⽅案

Device Root Key ---> Hard HUK ------> Other Key

                      /------> RPMB Key
Soft HUK --------------
                      \------> Secure Storage Key
```

## 10 Méthodes de débogage TA {#10-ta-debugging-methods}

### 10.1 Plates-formes OP-TEE v1 {#101-op-tee-v1-platforms}

Lorsque l'AT rencontre une grave erreur, elle imprime les informations de diagnostic comme suit.

```text
user TA data-abort at address 0x2a

 esr 0x92000021  ttbr0 0x400000852fc00   ttbr1 0x00000000   cidr 0x0

 cpu #4          cpsr 0x20000130

#32位平台打印r0-r12, sp, lr, pc(402000a0)
#64位平台打印x0-x30, sp_el0, elr(00000000402000a0)

Status of TA 8cccf200-2450-11e4-abe20002a5d5c52c (0x85109b0) (active)
- load addr : 0x40200000    ctx-idr: 4
- code area : 0x9200000 2097152
- stack: 0x9400000 stack:2048
TEEC_InvokeCommand failed with code 0xffff3024 origin 0x3
```

L'adresse virtuelle qui a causé l'exception est le pc ou elr dans la condition d'erreur. L'addr de charge est l'adresse virtuelle de la TA en cours d'exécution en mémoire. On peut connaître le décalage du code d'exception dans la TA, elr - load addr = 0x402000a0 - 0x40200000 = 0xa0. Dans le répertoire compilé, il y a un fichier nommé par uid.dmp dans le même répertoire que la TA. L'uuid.dmp est un fichier de démontage de la TA, qui identifie l'adresse offset de chaque fonction dans la TA. Rechercher a0 dans l'uid.dmp , comme suit, où testapp_ta.c:97 indique que le code d'exception est à la ligne 97 de testapp_ta.c . L'instruction à l'offset d'exception est `a0: 681b ldr r3, [r3, #0]`.

```text
/home/xxx/android/vendor/optee_test/ta/testapp/testapp_ta.c:97
      98:   6823        ldr r3, [r4, #0]
      9a:   2202        movs    r2, #2
      9c:   2161        movs    r1, #97 ; 0x61
9e:   4820        ldr r0, [pc, #128]  ; (120 <TA_InvokeCommandEntryPoint+0xa0>)
a0:   681b        ldr r3, [r3, #0]
a2:   4478        add r0, pc
a4:   3033        adds    r0, #51 ; 0x33
a6:   9301        str r3, [sp, #4]
a8:   4b1e        ldr r3, [pc, #120]  ; (124 <TA_InvokeCommandEntryPoint+0xa4>)
aa:   447b        add r3, pc
ac:   9300        str r3, [sp, #0]
ae:   2301        movs    r3, #1
b0:   f002 fbc0   bl  2834 <trace_printf>
```

### 10.2 Plates-formes OP-TEE v2 {#102-op-tee-v2-platforms}

Lorsque l'AT rencontre une grave erreur, elle imprime les informations de diagnostic comme suit.

```text
E/TC:? 0 User mode data-abort at address 0x2a (translation fault)
E/TC:? 0  esr 0x92000005  ttbr0 0x20000084a7020   ttbr1 0x00000000   cidr 0x0
E/TC:? 0  cpu #1          cpsr 0x20000130

#32位平台打印r0-r12, sp, lr, pc(c00870a4)
#64位平台打印x0-x30, sp_el0, elr(00000000c00870a4)

E/LD:  region  0: va 0xc0004000 pa 0x08600000 size 0x002000 flags rw-s (ldelf)
E/LD:  region  1: va 0xc0006000 pa 0x08602000 size 0x008000 flags r-xs (ldelf)
E/LD:  region  2: va 0xc000e000 pa 0x0860a000 size 0x001000 flags rw-s (ldelf)
E/LD:  region  3: va 0xc000f000 pa 0x0860b000 size 0x004000 flags rw-s (ldelf)
E/LD:  region  4: va 0xc0013000 pa 0x0860f000 size 0x001000 flags r--s
E/LD:  region  5: va 0xc0014000 pa 0x08625000 size 0x001000 flags rw-s (stack)
E/LD:  region  6: va 0xc0015000 pa 0x09201000 size 0x002000 flags rw-- (param)
E/LD:  region  7: va 0xc0087000 pa 0x00001000 size 0x009000 flags r-xs [0]
E/LD:  region  8: va 0xc0090000 pa 0x0000a000 size 0x00c000 flags rw-s [0]
E/LD:   [0] 8cccf200-2450-11e4-abe2-0002a5d5c52c @ 0xc0087000
E/LD:  Call stack:
E/LD:   0xc00870a4
E/LD:   0xc0088b21
E/LD:   0xc008d507
E/LD:   0xc008716c
```

Dans la sortie d'exception, pc ou elr est l'adresse à laquelle l'exception s'est produite. La région 0 à travers la région 8 identifie les segments TA en mémoire. L'adresse d'exception 0xc00870a4 est dans la région 7, donc `elr - region 7 : va = 0xc00870a4 - 0xc0087000 = 0xa4` est le décalage de l'instruction défaillante dans la TA. Le fichier uuid.dmp à côté de la TA est son démontage, l'enregistrement des décalages de fonction. Recherche a4 : `a4: 681b ldr r3, [r3, #0]` est l'instruction à l'exception offset, et `testapp_ta.c:101` identifie la ligne 101 de testapp_ta.c.

```text
/home/xxx/rk_px30_linux/external/optee_test/ta/testapp/testapp_ta.c:101
      9c:   6823        ldr r3, [r4, #0]
      9e:   2202        movs    r2, #2
      a0:   4d28        ldr r5, [pc, #160]  ; (144 <TA_InvokeCommandEntryPoint+0xc4>)
a2:   4e29        ldr r6, [pc, #164]  ; (148 <TA_InvokeCommandEntryPoint+0xc8>)
a4:   681b        ldr r3, [r3, #0]
a6:   447d        add r5, pc
a8:   447e        add r6, pc
aa:   3533        adds    r5, #51 ; 0x33
ac:   4628        mov r0, r5
ae:   9600        str r6, [sp, #0]
b0:   9301        str r3, [sp, #4]
b2:   2301        movs    r3, #1
b4:   f000 f912   bl  2dc <trace_printf>
```

### 10.3 Pile d'appel {#103-call-stack}

Pour voir la pile d'appel de la fonction entière ainsi que l'adresse d'exception, OP-TEE V2 fournit `export-ta_arm32/scripts/symbolize.py`. OP-TEE V1 ne supporte pas ce script. Étape 1: configurer le chemin du compilateur requis par le script pour correspondre à votre installation de compilateur local.

```text
#32位TA执⾏
export PATH=/home1/hisping/rk_px30_linux/prebuilts/gcc/linux-x86/arm/gcc-linaro-6.3.1-2017.05-x86_64_arm-linux-gnueabihf/bin:$PATH
export CROSS_COMPILE=arm-linux-gnueabihf-

#64位TA执⾏
export PATH=/home1/hisping/rk_px30_linux/prebuilts/gcc/linux-x86/aarch64/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu/bin:$PATH
export CROSS_COMPILE=aarch64-linux-gnu-
```

Étape 2, exécutez le script et les points de paramètre -d dans le répertoire compilé par TA.

```text
./export-ta_arm32/scripts/symbolize.py -d out/ta/testapp/
```

Étape 3: le script attend la sortie d'exception. Copiez et collez le journal des exceptions pour obtenir le résultat suivant; Call stack est la pile d'appel de fonction.

```text
I/TA: Hello Test App!
E/TC:? 0
E/TC:? 0 User mode data-abort at address 0x2a (translation fault)
E/TC:? 0  esr 0x92000005  ttbr0 0x20000084a7020   ttbr1 0x00000000   cidr 0x0
E/TC:? 0  cpu #1          cpsr 0x20000130
E/TC:? 0  x0  00000000000069ee x1  0000000000000062
E/TC:? 0  x2  0000000000000002 x3  000000000000002a
E/TC:? 0  x4  00000000c0014f30 x5  00000000c0014f40
E/TC:? 0  x6  00000000c0074080 x7  00000000c0074308
E/TC:? 0  x8  00000000c00742e8 x9  00000000c0014f30
E/TC:? 0  x10 0000000000000065 x11 00000000c007f2d8
E/TC:? 0  x12 0000000000000773 x13 00000000c0014f00
E/TC:? 0  x14 00000000c006cb0d x15 0000000000000000
E/TC:? 0  x16 0000000000000000 x17 0000000000000000
E/TC:? 0  x18 0000000000000000 x19 0000000000000000
E/TC:? 0  x20 0000000000000000 x21 0000000000000000
E/TC:? 0  x22 0000000000000000 x23 0000000000000000
E/TC:? 0  x24 0000000000000000 x25 0000000000000000
E/TC:? 0  x26 0000000000000000 x27 0000000000000000
E/TC:? 0  x28 0000000000000000 x29 0000000000000000
E/TC:? 0  x30 0000000000000000 elr 00000000c006b0a4
E/TC:? 0  sp_el0 00000000c0014f80
E/LD:  Status of TA 8cccf200-2450-11e4-abe2-0002a5d5c52c
E/LD:   arch: arm
E/LD:  region  0: va 0xc0004000 pa 0x08600000 size 0x002000 flags rw-s (ldelf)
E/LD:  region  1: va 0xc0006000 pa 0x08602000 size 0x008000 flags r-xs (ldelf)
E/LD:  region  2: va 0xc000e000 pa 0x0860a000 size 0x001000 flags rw-s (ldelf)
E/LD:  region  3: va 0xc000f000 pa 0x0860b000 size 0x004000 flags rw-s (ldelf)
E/LD:  region  4: va 0xc0013000 pa 0x0860f000 size 0x001000 flags r--s
E/LD:  region  5: va 0xc0014000 pa 0x08625000 size 0x001000 flags rw-s (stack)
E/LD:  region  6: va 0xc0015000 pa 0x09201000 size 0x002000 flags rw-- (param)
E/LD:  region  7: va 0xc006b000 pa 0x00001000 size 0x009000 flags r-xs [0] .ta_head .text
.rodata .ARM.extab .ARM.exidx .dynsym .dynstr .hash
E/LD:  region  8: va 0xc0074000 pa 0x0000a000 size 0x00c000 flags rw-s [0] .dynamic .got
.rel.got .data .bss .rel.dyn
E/LD:   [0] 8cccf200-2450-11e4-abe2-0002a5d5c52c @ 0xc006b000 (out/ta/testapp/8cccf200-2450-
11e4-abe2-0002a5d5c52c.elf)
E/LD:  Call stack:
E/LD:   0xc006b0a4 TA_InvokeCommandEntryPoint at ta/testapp/testapp_ta.c:98
E/LD:   0xc006cb0d entry_invoke_command at
/home/zhangzj/secure/optee_3.6.0/optee_os/lib/libutee/arch/arm/user_ta_entry.c:357
E/LD:   0xc00714f3 __ta_entry_c at export-ta_arm32/src/user_ta_header.c:48
E/LD:   0xc006b158 __ta_entry at export-ta_arm32/src/ta_entry_a32.S:20
```

## 11 Description de la mémoire {#11-memory-description}

### 11.1 OP-TEE V1 {#111-op-tee-v1}

| Plateforme | TEE_RAM | TA_RAM | SHMEM |
| --- | --- | --- | --- |
| RK312x | 1M | 12M | 1M |
| RK322x | 1M | 12M | 2M |
| RK3288 | 1M | 12M | 2M |
| RK3368 | 2M | 24M | 4M |
| RK3328/RK322xH | 2M | 24M | 4M |
| RK3399/RK3399Pro | 2M | 24M | 4M |

Note: Le système d'exploitation sécurisé fonctionne dans TEE_RAM. Le TA fonctionne dans TA_RAM. SHMEM est la mémoire partagée.

### 11.2 OP-TEE V2 {#112-op-tee-v2}

| Plateforme | TEE_RAM | TA_RAM | SHMEM |
| --- | --- | --- | --- |
| RK3326/PX30 | 2M | 4M | 2M |
| RK3358 | 2M | 4M | 2M |
| RK3308 | 2M | 1M | 1M |
| RK1808 | 2M | 1M | 1M |
| RV1109/RV1126 | 760K | 1M | 512K |
| RK3566/RK3568 | 2M | 12M | 2M |
| RK3588 | 2M | 12M | 2M |
| RK3528 | 2M | 4M | 2M |
| RK3562 | 2M | 4M | 2M |
| RV1106 | 1M | 1M | 512K |

Remarque : Le système d'exploitation sécurisé fonctionne dans TEE_RAM. Le TA fonctionne dans TA_RAM. SHMEM est la mémoire partagée. OP-TEE OS prend en charge l'impression d'informations de mémoire sécurisées, et les développeurs peuvent afficher les informations suivantes dans le journal de démarrage.

```text
I/TC: OP-TEE memory: TEEOS 0x200000 TA 0xc00000 SHM 0x200000
I/TC: Primary CPU initializing
I/TC: Primary CPU switching to normal world boot
```

Si la taille de l'impression du journal de démarrage ne correspond pas à la liste ci-dessus, l'impression l'emporte.

## 12 Stockage sécurisé {#12-secure-storage}

### 12.1 Partition {#121-partition}

1. Le stockage sécurisé est l'une des fonctions importantes de OP-TEE OS. Il est généralement utilisé pour stocker des données privées. Les données sont cryptées par OP-TEE OS et ensuite stockées dans la partition de sécurité ou la partition rpmb ou le système de fichiers Android/Linux. Il existe trois types de stockage sécurisé TEE : le premier, défini storageID=TEE_STORAGE_PRIVATE_RPMB dans le code TA, puis emmc rpmb est utilisé pour le stockage sécurisé. La taille rpmb varie pour chaque modèle d'emmc, généralement 4M. Le second, définit la partition de sécurité dans parameter.txt et définit storageID=TEE_STORAGE_PRIVATE_REE dans le code TA, puis le stockage sécurisé est stocké dans la partition de sécurité, qui est actuellement disponible à 512k.

La troisième, il n'y a pas de partition de sécurité définie dans parameter.txt et définit storageID=TEE_STORAGE_PRIVATE_REE dans le code TA, puis le stockage sécurisé est stocké dans le système de fichiers Android/Linux /metadata/tee ou /data/vendor/tee ou /data/tee (veuillez confirmer que le fournisseur a la permission d'accéder à ce répertoire), et l'espace total n'est pas limité. L'inconvénient est que le périphérique doit utiliser emmc et uboot ne peut pas définir CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION, Les données de sécurité dans l'étape uboot doivent être stockées dans le rpmb EMMC par défaut.

2. Stockage sécurisé du côté Uboot, veuillez consulter la section "TEE Driver in U-Boot".

3. Assurez-vous que l'appareil ne perd pas de puissance en écrivant des données de stockage sécurisé. La source rapporte des tests de protection contre les pertes de puissance, mais ne garantit pas l'intégrité du système de fichiers. Les développeurs devraient donc réduire les écritures de données importantes et maintenir des conditions stables pendant les opérations de données sécurisées. En théorie, RPMB offre une meilleure protection contre les pertes de puissance que la sécurité et le système de fichiers Android/Linux.

### 12.2 Essais de performance {#122-performance-testing}

Environnement de test source originale: OP-TEE V1, RK3399 dans la plate-forme Linux, fréquence fixe CPU à 1200000, fréquence fixe DDR à 200000000.

| Zone de stockage | Taille des données | Créer un fichier | Écrire | Lire | Supprimer le fichier |
| --- | --- | --- | --- | --- | --- |
| Système de fichiers Linux | 30K | 16ms | 67ms | 61ms | 19ms |
| Système de fichiers Linux | 4K | 17ms | 23ms | 13ms | 7ms |
| Système de fichiers Linux | 1K | 18ms | 16ms | 7ms | 6ms |
| Système de fichiers Linux | 32 | 23ms | 16ms | 7ms | 7ms |
| partition de sécurité | 30K | 97ms | 181ms | 54ms | 277ms |
| partition de sécurité | 4K | 101ms | 74ms | 14ms | 101ms |
| partition de sécurité | 1K | 104ms | 56ms | 7ms | 64ms |
| partition de sécurité | 32 | 103ms | 55ms | 7ms | 73ms |
| partition rpmb | 30K | 20ms | 233ms | 10ms | 7ms |
| partition rpmb | 4K | 20ms | 36ms | 3ms | 6ms |
| partition rpmb | 1K | 22ms | 14ms | 2ms | 6ms |
| partition rpmb | 32 | 27ms | 8ms | 2ms | 6ms |

Environnement de test source originale: OP-TEE V2, RK356x dans la plate-forme Linux, fréquence fixe CPU à 1416000, fréquence fixe DDR à 324000000.

| Zone de stockage | Taille des données | Créer un fichier | Écrire | Lire | Supprimer le fichier |
| --- | --- | --- | --- | --- | --- |
| Système de fichiers Linux | 30K | 17ms | 28ms | 3ms | 8ms |
| Système de fichiers Linux | 4K | 17ms | 11ms | 1ms | 8ms |
| Système de fichiers Linux | 1K | 18ms | 9ms | 1ms | 8ms |
| Système de fichiers Linux | 32 | 19ms | 8ms | 1ms | 7ms |
| partition de sécurité | 30K | 12ms | 12ms | 4ms | 12ms |
| partition de sécurité | 4K | 12ms | 3ms | 1ms | 11ms |
| partition de sécurité | 1K | 13ms | 2ms | 1ms | 11ms |
| partition de sécurité | 32 | 15ms | 3ms | 1ms | 14ms |
| partition rpmb | 30K | 23ms | 287ms | 16ms | 5ms |
| partition rpmb | 4K | 24ms | 50ms | 7ms | 6ms |
| partition rpmb | 1K | 23ms | 22ms | 5ms | 6ms |
| partition rpmb | 32 | 30ms | 12ms | 5ms | 5ms |

## 13 Description du BTP {#13-otp-description}

OTP est une mémoire programmable à un temps. La région OTP prend en charge plusieurs lectures mais seulement une fois écrite. Plusieurs zones OEM sont réservées dans Secure OTP pour répondre aux différents besoins d'utilisation des utilisateurs.

| Type OTP | Descriptif | Plates-formes prises en charge |
| --- | --- | --- |
| Clé de chiffrement OEM | Cette zone OEM stocke une clé utilisateur qui ne peut pas être modifiée après la programmation. La clé programmée peut ensuite être utilisée pour le chiffrement/décryptage. | rv1126, rv1109, rk3566, rk3568, rk3588, rk3576, rk3528, rk3562, rv1106, rv1103, rv1106b, rv1103b, rk3506, rv1126b |
| Zone OEM protégée | Seules les applications Trusted (TA) valides fonctionnant dans OP-TEE OS peuvent accéder à cette zone OEM. Le monde non sécurisé ne peut pas lire/écrire directement. Exemple : rk_test. | rk3308, px30, rk3326, rk3358, rk3566, rk3568, rk3588, rv1126, rv1109, rk3528, rk3562, rv1106, rv1103, rk3576, rv1106b, rv1103b, rk3506, rv1126b |
| Zone OEM non protégée | Accessible depuis U-Boot et UserSpace ; les données sont exposées dans la mémoire du monde non sécurisé. | rk3308, px30, rk3326, rk3358, rk3566, rk3568, rk3588, rv1106, rv1103, rk3528, rk3562, rk3576, rv1106b, rv1103b, rk3506 |

Pour plus de détails, veuillez consulter le document "Rockchip_Developer_Guide_OTP_EN.pdf"

## 14 Description de l'API TA {#14-ta-api-description}

### 14.1 Aperçu général {#141-overview}

RK fournit les API suivantes à deux fins : Pour les développeurs de se référer à la façon d'utiliser les API internes TEE Pour les développeurs d'utiliser les API directement

### 14.2 Valeur de retour de l'API {#142-api-return-value}

La valeur de retour des API est : TEE_SUCCESS : si la fonction exécute avec succès TEE_ERROR_BAD_PARAMETERS : si le paramètre est incorrect Autres : voir tee_api_defines.h

### 14.3 Description de l'API {#143-api-description}

#### 14.3.1 API Crypto {#1431-crypto-api}

##### 14.3.1.1 rk_crypto_malloc_ctx {#14311-rk_crypto_malloc_ctx}

```text
crypto_ctx_t *rk_crypto_malloc_ctx(void);
```

Description Demander une opération crypto-manipulation ressource. Paramètres Aucun.

##### 14.3.1.2 rk_crypto_free_ctx {#14312-rk_crypto_free_ctx}

```text
void rk_crypto_free_ctx(crypto_ctx_t **ctx);
```

Description Relâchez la poignée de fonctionnement cryptographique. Il devrait être exécuté pour libérer des ressources après que l'algorithme soit fait. Paramètres ctx: contexte crypto

##### 14.3.1.3 rk_hash_crypto {#14313-rk_hash_crypto}

```text
TEE_Result rk_hash_crypto(uint8_t *in, uint8_t *out, uint32_t in_len,
                          uint32_t out_len, uint32_t algo);
```

Description L'algorithme de digestage du hachage. Si vous devez saisir plusieurs fois le message, vous pouvez utiliser l'interface rk_hash_begin/update/finish. Paramètres dans: données d'entrée in_len: la longueur de l'entrée hors: données de sortie out_len: la longueur de sortie

algo: type d'algorithme; prend en charge TEE_ALG_MD5, TEE_ALG_SHA1, TEE_ALG_SHA224, TEE_ALG_SHA256,

TEE_ALG_SHA384, TEE_ALG_SHA512

##### 14.3.1.4 rk_hash_begin {#14314-rk_hash_begin}

```text
TEE_Result rk_hash_begin(crypto_ctx_t *ctx, uint32_t algo);
```

Description L'algorithme de digestage du hachage pour une opération d'initialisation multiple. Paramètres ctx: contexte crypto

algo: type d'algorithme; prend en charge TEE_ALG_MD5, TEE_ALG_SHA1, TEE_ALG_SHA224, TEE_ALG_SHA256,

TEE_ALG_SHA384, TEE_ALG_SHA512

##### 14.3.1.5 rk_hash_update {#14315-rk_hash_update}

```text
TEE_Result rk_hash_update(crypto_ctx_t *ctx, uint8_t *in, uint32_t in_len);
```

Description L'algorithme de digestage de hachage pour plusieurs, calcule le digest de l'entrée des données. Paramètres ctx: contexte crypto dans: données d'entrée in_len: la longueur de l'entrée

##### 14.3.1.6 rk_hash_finish {#14316-rk_hash_finish}

```text
TEE_Result rk_hash_finish(crypto_ctx_t *ctx, uint8_t *in, uint8_t *out,
                          uint32_t in_len, uint32_t *out_len);
```

Description L'algorithme de digestage de hachage pour plusieurs, calcule le digest de la dernière partie et produit le digest. Paramètres ctx: contexte crypto dans: données d'entrée in_len: la longueur de l'entrée hors: données de sortie out_len: la longueur de la sortie

##### 14.3.1.7 rk_cipher_crypto {#14317-rk_cipher_crypto}

```text
TEE_Result rk_cipher_crypto(uint8_t *in, uint8_t *out, uint32_t len,
                            uint8_t *key, uint32_t key_len, uint8_t *iv,
                            uint32_t algo, TEE_OperationMode mode);
```

Description Interface d'algorithme de chiffrement/décryptage symétrique. Si vous devez saisir plusieurs fois des données, vous pouvez utiliser l'interface rk_cipher_begin/update/finish. Paramètres dans: données d'entrée len: la longueur de l'entrée hors: clé de sortie: la clé utilisée pour le chiffrement key_len: la longueur de la clé, différents algo peut supporter différentes longueurs de clé iv: initialisation vector algo: type d'algorithme, support les suivants(OP-TEE V1 ne supporte pas l'algorithme SM)

```text
TEE_ALG_AES_ECB_NOPAD
TEE_ALG_AES_CBC_NOPAD
TEE_ALG_AES_CTR
TEE_ALG_AES_CTS
TEE_ALG_AES_XTS
TEE_ALG_SM4_ECB_NOPAD
TEE_ALG_SM4_CBC_NOPAD
TEE_ALG_SM4_CTR
TEE_ALG_DES_ECB_NOPAD
TEE_ALG_DES_CBC_NOPAD
TEE_ALG_DES3_ECB_NOPAD
TEE_ALG_DES3_CBC_NOPAD
```

mode: mode chiffrement ou déchiffrement.

##### 14.3.1.8 rk_set_padding {#14318-rk_set_padding}

```text
TEE_Result rk_set_padding(crypto_ctx_t *ctx, int padding);
```

Description Définit le mode de rembourrage pour les données chiffrées/décryptées. Paramètres ctx: rembourrage de contexte crypto: voir rk_padding_t pour les modes pris en charge

##### 14.3.1.9 rk_cipher_begin {#14319-rk_cipher_begin}

```text
TEE_Result rk_cipher_begin(crypto_ctx_t *ctx, uint8_t *key, uint32_t key_len,
                           uint8_t *iv, uint32_t algo, TEE_OperationMode mode);
```

Description L'opération d'initialisation de l'algorithme symétrique de chiffrement/décryptage pour plusieurs. Paramètres ctx: clé contextuelle crypto: la clé utilisée pour chiffrer key_len: la longueur de la clé, différents algo peut supporter différentes longueurs de clé iv: initialisation vector algo: type d'algorithme, support les suivants(OP-TEE V1 ne supporte pas l'algorithme SM)

```text
TEE_ALG_AES_ECB_NOPAD
TEE_ALG_AES_CBC_NOPAD
TEE_ALG_AES_CTR
TEE_ALG_AES_CTS
TEE_ALG_AES_XTS
TEE_ALG_SM4_ECB_NOPAD
TEE_ALG_SM4_CBC_NOPAD
TEE_ALG_SM4_CTR
TEE_ALG_DES_ECB_NOPAD
TEE_ALG_DES_CBC_NOPAD
TEE_ALG_DES3_ECB_NOPAD
TEE_ALG_DES3_CBC_NOPAD
```

mode: mode chiffrement ou déchiffrement.

##### 14.3.1.10 rk_cipher_update {#143110-rk_cipher_update}

```text
TEE_Result rk_cipher_update(crypto_ctx_t *ctx, uint8_t *in, uint8_t *out,
                            uint32_t in_len, uint32_t *out_len);
```

Description Chiffrer/décrypter les données d'entrée de l'algorithme symétrique de chiffrement/décryptage pour plusieurs. Paramètres ctx: contexte crypto dans: données d'entrée in_len: la longueur de l'entrée hors: données de sortie out_len: la longueur de la sortie

##### 14.3.1.11 rk_cipher_finish {#143111-rk_cipher_finish}

```text
TEE_Result rk_cipher_finish(crypto_ctx_t *ctx, uint8_t *out, uint32_t *out_len);
```

Description Finissez l'opération de chiffrement/décryptage de l'algorithme symétrique de chiffrement/décryptage pour plusieurs. Paramètres ctx: contexte crypto en dehors: données de sortie out_len: la longueur de sortie

##### 14.3.1.12 rk_ae_begin {#143112-rk_ae_begin}

```text
TEE_Result rk_ae_begin(crypto_ctx_t *ctx, uint8_t *key, uint32_t key_len,
                       uint8_t *iv, uint32_t iv_len,
                       uint32_t add_len, uint32_t tag_len,
                       uint32_t payload_len, uint32_t algo, TEE_OperationMode mode);
```

Description Opérations d'initialisation des algorithmes AES-CCM ou AES-GCM. Paramètres ctx: clé contextuelle crypto: la clé pour le calcul key_len: la longueur de la clé, supporte 16, 24, 32 iv: le vecteur d'initialisation iv_len: la longueur de iv add_len: la longueur ADD de l'AES-CCM tag_len: la longueur de l'étiquette (bit), AES-GCM supporte 128, 120, 112, 104, 96, et AES-CCM prend en charge 128, 112, 96, 80, 64, 48, 32 payload_len: la longueur de charge utile de l'algo AES-CCM: type d'algorithme, support TEE_ALG_AES_GCM, mode TEE_ALG_AES_CCM: mode chiffrement ou décryptage

##### 14.3.1.13 rk_ae_update {#143113-rk_ae_update}

```text
TEE_Result rk_ae_update(crypto_ctx_t *ctx, uint8_t *in, uint8_t *out,
                        uint32_t in_len, uint32_t *out_len,
                        rk_ae_update_type_t is_aad);
```

Description Chiffre/décrypte les données d'entrée pour les algorithmes AES-CCM ou AES-GCM. Paramètres ctx: contexte crypto dans: données d'entrée in_len: la longueur de l'entrée hors: données de sortie out_len: la longueur de la sortie is_add: identifie s'il y a AAD(Données supplémentaires d'authentification)

##### 14.3.1.14 rk_ae_finish {#143114-rk_ae_finish}

```text
TEE_Result rk_ae_finish(crypto_ctx_t *ctx, uint8_t *in, uint8_t *out,
                        uint8_t *tag, uint32_t in_len,
                        uint32_t *out_len, uint32_t *tag_len);
```

Description Terminez l'opération de chiffrement/décryptage pour les algorithmes AES-CCM ou AES-GCM. Paramètres ctx: contexte crypto dans: les dernières données d'entrée in_len: la longueur des dernières données d'entrée en dehors: les données de sortie out_len: la longueur de l'étiquette de sortie: l'étiquette de sortie tag_len: la longueur de l'étiquette

##### 14.3.1.15 rk_gen_rsa_key {#143115-rk_gen_rsa_key}

```text
TEE_Result rk_gen_rsa_key(rsa_key_t *rsa_key, uint32_t key_len,
                          uint64_t public_exponent);
```

Description Générer aléatoirement des paires de clés RSA. Paramètres rsa_key: les paires de clés RSA de sortie key_len: la longueur des clés RSA (octet), supporte 32, 64, 96, 128, 192, 256, 384, 512 public_exponent: exposant public, supporte 3, 65537

##### 14.3.1.16 rk_rsa_crypto {#143116-rk_rsa_crypto}

```text
TEE_Result rk_rsa_crypto(uint8_t *in, uint8_t *out, uint32_t len,
                         rsa_key_t *key, uint32_t algo, TEE_OperationMode mode);
```

Description Algorithmes de chiffrement/décryptage RSA. Vous pouvez également utiliser l'interface rk_rsa_begin/finish. Paramètres dans: données d'entrée

len: la longueur de l'entrée hors: la clé de sortie: la clé RSA algo: le mode rembourrage de RSA, prend en charge:

```text
TEE_ALG_RSAES_PKCS1_V1_5
TEE_ALG_RSAES_PKCS1_OAEP_MGF1_SHA1
TEE_ALG_RSAES_PKCS1_OAEP_MGF1_SHA224
TEE_ALG_RSAES_PKCS1_OAEP_MGF1_SHA256
TEE_ALG_RSAES_PKCS1_OAEP_MGF1_SHA384
TEE_ALG_RSAES_PKCS1_OAEP_MGF1_SHA512
TEE_ALG_RSA_NOPAD
```

mode: le mode RSA, prend en charge TEE_MODE_ENCRYPT et TEE_MODE_DECRYPT

##### 14.3.1.17 rk_rsa_sign {#143117-rk_rsa_sign}

```text
TEE_Result rk_rsa_sign(uint8_t *digest, uint8_t *signature, uint32_t digest_len,
                       uint32_t *signature_len, rsa_key_t *key,
                       uint32_t salt_len, uint32_t algo, TEE_OperationMode mode);
```

Description Algorithme de vérification/signature RSA. Vous pouvez également utiliser l'interface rk_rsa_begin/finish. Paramètres digest: digest value signature: la valeur de sortie du signe, ou la valeur d'entrée à vérifier digest_len: la longueur du digest signature_len: la longueur de la clé de signature: RSA key salt_len: la longueur du sel, il est facultatif, si elle est 0 alors la longueur du sel est égale à l'algo de longueur du digest: algorithme, voir GPD_TEE_Internal_Core_API_Specification, Tableau 6-4 pour les détails mode: le mode de RSA, prend en charge TEE_MODE_SIGN et TEE_MODE_VERIFY

##### 14.3.1.18 rk_set_sign_mode {#143118-rk_set_sign_mode}

```text
TEE_Result rk_set_sign_mode(crypto_ctx_t *ctx, unsigned int mode);
```

Description Définissez le mode de signe RSA, les données de signe ou le digest de signe. Paramètres

ctx: mode contextuel crypto: SIGN_DATA pour la signature des données et SIGN_DIGEST pour la signature digest

##### 14.3.1.19 rk_rsa_begin {#143119-rk_rsa_begin}

```text
TEE_Result rk_rsa_begin(crypto_ctx_t *ctx, rsa_key_t *key,
                        uint32_t algo, TEE_OperationMode mode);
```

Description: Initialiser le chiffrement, le décryptage, la signature ou la vérification de RSA. Paramètres: ctx: contexte d'opération; clé: RSA; algo: mode de rembourrage de l'algorithme, avec algorithmes autorisés selon le mode (voir GPD_TEE_Internal_Core_API_Specification, tableau 6-4); mode: prend en charge TEE_MODE_ENCRYPT, TEE_MODE_DECRYPT, TEE_MODE_SIGN et TEE_MODE_VERIFY.

##### 14.3.1.20 rk_rsa_finish {#143120-rk_rsa_finish}

```text
TEE_Result rk_rsa_finish(crypto_ctx_t *ctx, uint8_t *in, uint8_t *out,
                         uint32_t in_len, uint32_t *out_len, uint32_t salt_len);
```

Description Algorithme RSA exécuté après rk_rsa_begin . Paramètres ctx: contexte crypto dans: données d'entrée in_len: la longueur de l'entrée hors: données de sortie out_len: la longueur de sortie salt_len: la longueur du sel, il est facultatif

##### 14.3.1.21 rk_gen_ec_key {#143121-rk_gen_ec_key}

```text
TEE_Result rk_gen_ec_key(ec_key_t *ec_key, uint32_t key_len, uint32_t curve);
```

Description: Générer aléatoirement une paire de clés publiques/privées ECC.

Paramètres: ec_key: paire de clés publiques/privées générées par ECC; key_len: longueur de la clé en bits, supportant 192, 224, 256, 384 et 521; courbe: courbe ECC, voir tee_api_defines.h pour les courbes supportées.

##### 14.3.1.22 rk_ecdh_genkey {#143122-rk_ecdh_genkey}

```text
TEE_Result rk_ecdh_genkey(uint8_t *private, uint8_t *publicx, uint32_t *publicy,
                          uint32_t algo,  uint32_t curve,
                          uint32_t keysize, uint8_t *out);
```

Description Effectuer l'ECDH pour négocier la clé symétrique. Paramètres privés: ECC privé clé publiquex: X-coordonné de ECC public clé publique: Y-coordonné de ECC public clé

algo: prend en charge TEE_ALG_ECDH_P192, TEE_ALG_ECDH_P224, TEE_ALG_ECDH_P256, TEE_ALG_ECDH_P384,

TEE_ALG_ECDH_P521

courbe: courbe ECC; prend en charge TEE_ECC_CURVE_NIST_P192, TEE_ECC_CURVE_NIST_P224,

TEE_ECC_CURVE_NIST_P256, TEE_ECC_CURVE_NIST_P384, TEE_ECC_CURVE_NIST_P521. keysize: la longueur de la clé en bits, supportant 192, 224, 256, 384 et 521. out: la clé symétrique dérivée.

##### 14.3.1.23 rk_ecdsa_sign {#143123-rk_ecdsa_sign}

```text
TEE_Result rk_ecdsa_sign(uint8_t *digest, uint8_t *signature,
                         uint32_t digest_len, uint32_t *signature_len,
                         ec_key_t *key, uint32_t algo, TEE_OperationMode mode);
```

Description L'algorithme de vérification/signation ECDSA. Vous pouvez également utiliser l'interface rk_ecdsa_begin/finish. Paramètres digest: signature de digest en entrée: signature de sortie, ou signature d'entrée pour digest_len vérifié: la longueur du digest en entrée signature_len: la longueur de la clé de signature: clé ECC

algo: prend en charge le mode TEE_ALG_ECDSA_P224, TEE_ALG_ECDSA_P256, TEE_ALG_ECDSA_P384 et TEE_ALG_ECDSA_P521.: prend en charge le mode TEE_MODE_SIGN et TEE_MODE_VERIFY.

##### 14.3.1.24 rk_ecdsa_begin {#143124-rk_ecdsa_begin}

```text
TEE_Result rk_ecdsa_begin(crypto_ctx_t *ctx, ec_key_t *key,
                          uint32_t algo,TEE_OperationMode mode);
```

Description: Initialiser la signature ou la vérification ECDSA. Paramètres: ctx: contexte d'opération; clé: clé ECC; algo: supporte TEE_ALG_ECDSA_P224, TEE_ALG_ECDSA_P256, TEE_ALG_ECDSA_P384 et TEE_ALG_ECDSA_P521; mode: supporte TEE_MODE_SIGN et TEE_MODE_VERIFY.

##### 14.3.1.25 rk_ecdsa_finish {#143125-rk_ecdsa_finish}

```text
TEE_Result rk_ecdsa_finish(crypto_ctx_t *ctx, uint8_t *in, uint8_t *out,
                           uint32_t in_len, uint32_t *out_len);
```

Description ECDSA signe le digest d'entrée ou vérifie le digest d'entrée et la signature. Paramètres ctx: contexte crypto dans: digest d'entrée ou de sortie: signature de sortie, ou signature d'entrée pour in_len vérifié: la longueur de l'entrée out_len: la longueur de sortie

##### 14.3.1.26 rk_sm2_pke {#143126-rk_sm2_pke}

```text
TEE_Result rk_sm2_pke(uint8_t *in, uint32_t in_len, uint8_t *out,
                      uint32_t *out_len, ec_key_t *key,
                      uint32_t algo, TEE_OperationMode mode);
```

Description Le chiffrement/décryptage SM2. OP-TEE V1 ne supporte pas cette interface.

Paramètres dans: données d'entrée in_len: la longueur de l'entrée hors: données de sortie out_len: la longueur de la clé de sortie: SM2 algo clé: algorithme, prend en charge le mode TEE_ALG_SM2_PKE: mode, prend en charge TEE_MODE_ENCRYPT et TEE_MODE_DECRYPT

##### 14.3.1.27 rk_sm2_dsa_sm3 {#143127-rk_sm2_dsa_sm3}

```text
TEE_Result rk_sm2_dsa_sm3(uint8_t *digest, uint32_t digest_len,
                          uint8_t *signature, uint32_t *signature_len,
                          ec_key_t *key, uint32_t algo, TEE_OperationMode mode);
```

Description SM2 signe/vérifie. OP-TEE V1 ne supporte pas cette interface. Paramètres digest: SM3 digest digest_len: la longueur du digest SM3, fixé à 32 signatures: signature de sortie, ou signature d'entrée pour signature_len vérifié: la longueur de la clé de signature: SM2 algo clé: algorithme, supporte le mode TEE_ALG_SM2_DSA_SM3: mode, supporte TEE_MODE_SIGN et TEE_MODE_VERIFY

##### 14.3.1.28 rk_sm2_kep_genkey {#143128-rk_sm2_kep_genkey}

```text
TEE_Result rk_sm2_kep_genkey(rk_sm2_kep_parms *kep_parms, uint8_t *share_key,
                             uint32_t share_key_len, uint8_t *conf_out);
```

Description Algorithme ECDH basé sur SM2. OP-TEE V1 ne supporte pas cette interface. Paramètres kep_parms: SM2 informations clés, contient la clé privée de A et la clé publique de B share_key: clé symétrique de sortie share_key_len: la longueur de share_key conf_out: informations pour la validation

##### 14.3.1.29 rk_mac_crypto {#143129-rk_mac_crypto}

```text
TEE_Result rk_mac_crypto(uint8_t *in, uint8_t *out, uint32_t in_len,
                         uint32_t *out_len, uint8_t *key, uint32_t key_len,
                         uint8_t *iv, uint32_t algo);
```

Description Calcul MAC. Vous pouvez utiliser l'interface rk_mac_begin/update/finish pour plusieurs calculs. Paramètres dans: données d'entrée in_len: la longueur de l'entrée hors: données de sortie out_len: la longueur de la clé de sortie: clé MAC key_len: la longueur de la clé iv: vecteur d'initialisation

algo: algorithme MAC (OP-TEE V1 ne prend pas en charge SM), TEE_ALG_HMAC_MD5, TEE_ALG_HMAC_SHA1,

TEE_ALG_HMAC_SHA256, TEE_ALG_AES_CMAC, TEE_ALG_HMAC_SM3

##### 14.3.1.30 rk_mac_begin {#143130-rk_mac_begin}

```text
TEE_Result rk_mac_begin(crypto_ctx_t *ctx, uint8_t *key, uint32_t key_len,
                        uint8_t *iv, uint32_t algo);
```

Description Opération d'initialisation pour le calcul multiple de MAC. Paramètres ctx: clé contextuelle crypto: clé MAC key_len: la longueur de la clé iv: vecteur d'initialisation

algo: algorithme MAC (OP-TEE V1 ne prend pas en charge SM), TEE_ALG_HMAC_MD5, TEE_ALG_HMAC_SHA1,

TEE_ALG_HMAC_SHA256, TEE_ALG_AES_CMAC, TEE_ALG_HMAC_SM3

##### 14.3.1.31 rk_mac_update {#143131-rk_mac_update}

```text
TEE_Result rk_mac_update(crypto_ctx_t *ctx, uint8_t *in, uint32_t in_len);
```

Descriptif

Pour le calcul de la MAC par paliers, accumulez les données d'entrée pour calculer la MAC. Paramètres : ctx : contexte d'opération; dans : données d'entrée; in_len : longueur des données d'entrée.

##### 14.3.1.32 rk_mac_finish {#143132-rk_mac_finish}

```text
TEE_Result rk_mac_finish(crypto_ctx_t *ctx, uint8_t *in, uint8_t *mac,
                         uint32_t in_len, uint32_t *mac_len, rk_mac_mode_t mode);
```

Description Saisissez la dernière partie des données et calculez la MAC ou vérifiez la MAC. Paramètres ctx: contexte crypto dans: la dernière partie des données d'entrée in_len: la longueur de mac: mode=RK_MAC_SIGN - sortie calcule la valeur MAC; mode=RK_MAC_VERIFY - entrée la valeur MAC qui est vérifiée mac_len: la longueur du mode mac: voir mac

##### 14.3.1.33 rk_hkdf_genkey {#143133-rk_hkdf_genkey}

```text
TEE_Result rk_hkdf_genkey(uint8_t *ikm, uint32_t ikm_len,
                          uint8_t *salt, uint32_t salt_len,
                          uint32_t *info, uint32_t info_len,
                          uint32_t algo, uint32_t okm_len, uint8_t *okm);
```

Description Dérivation de clé HKDF. Paramètres ikm: mot de passe d'entrée ikm_len: la longueur du sel d'ikm: le sel d'entrée salt_len: la longueur du sel info: l'entrée info info_len: la longueur de l'info

algo: prend en charge TEE_ALG_HKDF_MD5_DERIVE_KEY, TEE_ALG_HKDF_SHA1_DERIVE_KEY,

TEE_ALG_HKDF_SHA224_DERIVE_KEY, TEE_ALG_HKDF_SHA256_DERIVE_KEY, TEE_ALG_HKDF_SHA384_DERIVE_KEY, TEE_ALG_HKDF_SHA512_DERIVE_KEY. okm_len: la longueur de la clé dérivée demandée; okm: la clé dérivée.

##### 14.3.1.34 rk_pkcs5_pbkdf2_hmac {#143134-rk_pkcs5_pbkdf2_hmac}

```text
TEE_Result rk_pkcs5_pbkdf2_hmac(uint8_t *password, uint32_t password_len,
                                uint8_t *salt, uint32_t salt_len,
                                uint32_t iterations, uint32_t algo,
                                uint32_t key_len, uint8_t *out_key);
```

Description Dérivation de clé en spécifiant le sel, le nombre d'itérations et le mot de passe. Paramètres mot de passe: mot de passe d'entrée password_len: la longueur du mot de passe sel: sel d'entrée salt_len: la longueur des itérations de sel: nombre d'itération d'entrée algo: algorithme, supporte TEE_ALG_PBKDF2_HMAC_SHA1_DERIVE_KEY key_len: la longueur de la clé out_key: clé de sortie

#### 14.3.2 API de Crypto HW {#1432-hw-crypto-api}

##### 14.3.2.1 rk_user_ta_cipher {#14321-rk_user_ta_cipher}

```text
TEE_Result rk_user_ta_cipher(rk_cipher_config *config, uint8_t *src, uint32_t len)
```

Description User TA utilise le matériel Crypto pour le chiffrement et le décryptage. Paramètres de configuration: Paramètres d'algorithme, utilisés pour configurer le type d'algorithme, le mode algorithme, la clé, etc. src: Données d'entrée et de sortie len: Longueur des données Code source Le code de référence est situé dans le projet rk_tee_user.

##### 14.3.2.2 rk_keylad_hmac {#14322-rk_keylad_hmac}

```text
TEE_Result rk_keylad_hmac(uint32_t algo, enum RK_OEM_OTP_KEYID otp_keyid,
                          uint32_t key_len, uint8_t *msg, uint32_t msg_len,
                          uint8_t *mac, uint32_t *mac_len)
```

Description L'utilisateur TA utilise la clé spécifiée dans OTP et appelle le matériel Crypto pour le calcul HMAC. Veuillez vous référer à l'API OTP pour graver la clé avant d'appeler cette interface. Seulement supporté par certaines plateformes, si l'interface n'est pas prise en charge, TEE_ERROR_NOT_SUPPORTED est retourné. Paramètres algo: Algorithm type otp_keyid: Key index in OTP key_len: Key length msg: Input message msg_len: Longueur du message d'entrée mac: Output data mac_len: Longueur des données de sortie Code source Le code de référence se trouve dans le projet rk_tee_user.

##### 14.3.2.3 rk_keylad_cipher {#14323-rk_keylad_cipher}

```text
TEE_Result rk_keylad_cipher(enum RK_OEM_OTP_KEYID otp_keyid,
                            rk_cipher_config *config,
                            uint8_t *src, uint32_t len);
```

Description User TA utilise la clé spécifiée dans OTP et appelle le matériel Crypto pour le chiffrement et le décryptage. Veuillez vous référer à l'API OTP pour graver la clé avant d'appeler cette interface. Seulement supporté par certaines plateformes, si l'interface n'est pas prise en charge, TEE_ERROR_NOT_SUPPORTED est retourné. Paramètres otp_keyid: Index de la clé dans la configuration OTP: Paramètres d'algorithme, utilisé pour configurer le type d'algorithme, le mode algorithme, la longueur de la clé, etc. src: Données d'entrée et de sortie len: Longueur des données Code source:

Le code de référence est situé dans le projet rk_tee_user.

#### API TRNG 14.3.3 {#1433-trng-api}

##### 14.3.3.1 rk_get_trng {#14331-rk_get_trng}

```text
TEE_Result rk_get_trng(uint8_t *buffer, uint32_t size);
```

Description: L'utilisateur TA obtient des numéros aléatoires générés par le matériel. Seules certaines plateformes supportent cette interface ; les plateformes non prises en charge retournent TEE_ERROR_NOT_SUPPORTED. Paramètres: tampon: sortie de données matérielles aléatoires; sa mémoire attribuée doit être au moins des octets de taille; taille: la longueur de données aléatoires demandée. Code source: code de référence est dans le projet rk_tee_user.

#### 14.3.4 API clé dérivée {#1434-derive-key-api}

##### 14.3.4.1 rk_derive_ta_unique_key {#14341-rk_derive_ta_unique_key}

```text
TEE_Result rk_derive_ta_unique_key(uint8_t *extra, uint16_t extra_size, uint8_t *key,
uint16_t key_size)
```

Description: L'utilisateur TA obtient une clé dérivée de la clé unique matérielle. Chaque puce reçoit une clé unique matérielle pendant la production, de sorte que les clés dérivées de celle-ci sont uniques. OP-TEE V1 ne supporte pas cette interface; OP-TEE V1 peut utiliser TEE_DerivekeyFromHard à la place. Paramètres: extra: données d'entrée pour dériver différentes clés; extra_size: longueur des données d'entrée; clé: clé dérivée; key_size: longueur des clés. Code source: code de référence est dans le projet rk_tee_user.

#### API OTP 14.3.5 {#1435-otp-api}

##### 14.3.5.1 rk_otp_size {#14351-rk_otp_size}

```text
TEE_Result rk_otp_size(uint32_t *otp_size);
```

Description L'utilisateur TA obtient la taille totale de la zone OEM protégée en OTP sécurisé. Paramètres otp_size: retourner la taille OTP Code source Le code de référence est situé dans le projet rk_tee_user. Veuillez consulter la section "Zone OEM protégée" dans -Rockchip_Developer_Guide_OTP_EN.pdf pour plus de détails.

##### 14.3.5.2 rk_otp_read {#14352-rk_otp_read}

```text
TEE_Result rk_otp_read(uint32_t offset, uint8_t *data, uint32_t len);
```

Description: L'utilisateur TA lit les données de la zone OEM protégée dans un OTP sécurisé. Paramètres: offset: position offset dans la zone OTP à lire; données: données OTP retournées, avec un espace alloué pas plus petit que len; len: l'espace de lecture demandé. Code source: code de référence est dans le projet rk_tee_user. Voir la section Zone OEM protégée de Rockchip_Developer_Guide_OTP_EN.pdf pour plus de détails.

##### 14.3.5.3 rk_otp_write {#14353-rk_otp_write}

```text
TEE_Result rk_otp_write(uint32_t offset, uint8_t *data, uint32_t len);
```

Description: L'utilisateur TA écrit des données dans la zone OEM protégée dans OTP sécurisé. Paramètres: offset: position offset dans la zone OTP à écrire.

données: données à écrire à OTP; len: longueur des données. Code source: code de référence est dans le projet rk_tee_user. Voir la section Zone OEM protégée de Rockchip_Developer_Guide_OTP_EN.pdf pour plus de détails.

##### 14.3.5.4 rk_write_oem_otp_key {#14354-rk_write_oem_otp_key}

```text
TEE_Result rk_write_oem_otp_key(enum RK_OEM_OTP_KEYID key_id,
                                uint8_t *key, uint32_t key_len)
```

Description L'utilisateur TA grave la clé pour OTP. Paramètres key_id: Clé d'index clé: Clé à écrire dans OTP key_len: Longueur de la clé Code source Le code de référence est situé dans le projet rk_tee_user. Veuillez consulter la section "Clip de chiffre OEM" dans -Rockchip_Developer_Guide_OTP_EN.pdf.

##### 14.3.5.5 rk_is_oem_otp_key_written {#14355-rk_is_oem_otp_key_written}

```text
TEE_Result rk_is_oem_otp_key_written(enum RK_OEM_OTP_KEYID key_id, bool *is_written)
```

Description L'utilisateur TA vérifie si la clé a été gravée. Lorsque la clé est verrouillée, cette interface retournera le code d'erreur TEE_ERROR_ACCESS_DENIED. Paramètres key_id: Index de la clé is_written: 0 non gravé, 1 gravé Code source Le code de référence est situé dans le projet rk_tee_user. Veuillez consulter la section "Clip de clé OEM" dans - -Rockchip_Developer_Guide_OTP_EN.pdf.

##### 14.3.5.6 rk_oem_otp_key_set_read_lock {#14356-rk_oem_otp_key_set_read_lock}

```text
TEE_Result rk_oem_otp_key_set_read_lock(enum RK_OEM_OTP_KEYID key_id)
```

Description L'utilisateur TA verrouille la clé. Une fois la clé verrouillée, le processeur ne pourra pas y accéder, ce qui signifie que le logiciel n'a pas le droit de lire ou d'écrire la clé et ne peut la lire et l'utiliser que par Crypto matériel. Seules certaines plateformes supportent la clé de verrouillage. Paramètres key_id: Index de la clé Code source Le code de référence est situé dans le projet rk_tee_user. Veuillez consulter la section "Cripher de chiffre" dans -Rockchip_Developer_Guide_OTP_EN.pdf pour plus de détails.

## 15 Description de la PTA {#15-pta-description}

### 15.1 Aperçu général {#151-overview}

PTA est une application intégrée au système d'exploitation TEE, également connu sous le nom de TA interne. PTA fournit des API aux développeurs à deux fins : Mettre en œuvre des fonctionnalités non disponibles dans l'API interne TEE Pour les développeurs de se référer aux méthodes d'appel ou directement en utilisant des API

### 15.2 Fonction PTA {#152-pta-function}

#### 15.2.1 Stockage sécurisé {#1521-secure-storage}

Cette fonction est utilisée pour stocker des données importantes, qui est crypté par TEE OS et stocké dans les partitions de sécurité, les partitions rpmb, et les systèmes de fichiers Android/Linux. Par défaut, l'utilisateur TA appelle l'API interne TEE pour un stockage sécurisé, mais U-Boot doit aussi stocker des données critiques. Par conséquent, PTA a ouvert une interface de stockage sécurisée pour elle, et la zone de stockage peut être sélectionnée par des paramètres à l'intérieur de l'interface.

#### 15.2.2 R&E du BTP {#1522-otp-rw}

OTP est un périphérique de stockage unique qui ne peut être modifié après l'écriture des données. L'API interne TEE n'a pas d'interfaces OTP, de sorte que la PTA implémente les fonctions de lecture et d'écriture OTP et fournit des interfaces au monde extérieur. L'interface PTA OTP peut être utilisée pour programmer les données suivantes:

| Données du Bureau du Procureur | Objectif |
| --- | --- |
| Sécurité de la marche publique | Valider la clé publique pendant Secure Boot |
| Attribut AVB Hash | Valider le certificat d'attribut dans le processus AVB |
| Clé de chiffrement OEM | Clé de chiffrement/décryptage pour le matériel Crypto |
| Zone OEM non protégée | Données OEM non sensibles accessibles au monde non sécurisé |
| Zone OEM protégée | Données OEM sensibles accessibles uniquement au monde sécurisé |
| Clé de chiffrement de l'AT | Décrypter une TA chiffrée lorsque TEE OS la charge |
| Données de chiffrement OEM | Protection contre les copies de cartes |
| HOTEL | Clé unique matérielle d'OEM; voir la section sur la sélection de la sécurité forte/faible |

#### 15.2.3 Crypto du matériel {#1523-hardware-crypto}

L'API interne TEE fournit des fonctions de chiffrement et de décryptage par défaut, les fonctions de chiffrement et de déchiffrement du matériel Crypto sont implémentées par PTA et fournissent des interfaces au monde extérieur. L'interface PTA Crypto prend en charge DES, TDES, AES, SM4 algorithmes symétriques de chiffrement et de déchiffrement, et supporte l'utilisation de clés spécifiées dans OTP. L'interface PTA Crypto prend en charge l'algorithme HMAC et permet l'utilisation de clés spécifiées dans OTP.

#### 15.2.4 Numéro du matériel aléatoire {#1524-hardware-random-number}

L'API interne TEE n'a pas d'interface de nombres aléatoires, de sorte que la PTA implémente la fonction d'obtenir des nombres aléatoires réels et fournit une interface au monde extérieur. L'interface PTA TRNG supporte l'obtention de nombres aléatoires réels de toute longueur, qui sont générés par le matériel et répondent aux exigences de vrais nombres aléatoires.

#### 15.2.5 Dérivation de clé unique en matériel {#1525-hardware-unique-key-derivation}

L'API interne TEE n'a pas d'interface de dérivation de clé unique matérielle, donc cette fonction est implémentée en PTA et une interface est fournie au monde extérieur. HUK est injecté lors de la production de chaque puce, HUK est un nombre aléatoire généré par un véritable appareil de nombre aléatoire, assurant que le HUK de chaque puce est différent,La clé dérivée de HUK a un caractère unique.

### 15.3 Méthode PTA d'appel {#153-call-pta-method}

Le code source de l'interface d'appel U-Boot se réfère à u-boot/lib/optee_clientApi, La description de l'interface se réfère au chapitre Optee Client dans le Rockchip_Developer_Guide_UBoot_Nextdev_EN . Le code source pour UserSpace appelant l'interface se réfère à librkcrypto, La description de l'interface se réfère à Rockchip_Developer_Guide_Crypto_HWRNG_EN.pdf . Pour l'utilisateur TA, voir rk_tee_user pour le code source de l'interface et la section Description de l'API TA de ce document pour la documentation de l'interface.

## 16 Référence {#16-reference}

ARM TrustZone: https://developer.arm.com/ip-products/security-ip/trustzone GlobalPlatform: https://globalplatform.org/ Ce site Web peut télécharger CA development API reference documents: TEE Client API Specification TA development API reference document: TEE Internal Core API Specification Et d'autres documents de référence d'architecture.

{% endraw %}
