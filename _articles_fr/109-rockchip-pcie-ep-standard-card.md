---
title: 'Guide de carte standard PCIe EP complet Rockchip: Connexion de puces, DMA, Mémoire et Acceptation'
description: 'Guide de carte standard PCIe EP complet pour puces: Connexion, DMA, Mémoire et Acceptation — V3.2.0, RK3588/RK3568/RK1820.'
excerpt: 'Guide de carte standard PCIe EP complet pour puces: Connexion, DMA, Mémoire et Acceptation — V3.2.0, RK3588/RK3568/RK1820.'
translation_key: 109-rockchip-pcie-ep-standard-card
slug: 109-rockchip-pcie-ep-standard-card
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- PCIe
- DMA
- RK3588
- RK3568
- RK1820
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

> Différences entre les sources de la figure : certaines bitmaps intégrées au PDF anglais conservent des étiquettes chinoises. Sa page 19 répète un diagramme de flux tampon, tandis que la première figure chinoise correspondante de la page 18 montre l'architecture du logiciel. Les figures suivent leurs originaux respectifs; EN/RU/DE utilisent des images intégrées au PDF anglais, pas entièrement des oeuvres d'art localisées en anglais. L'exemple de page d'Huge montre 16 × 32768 kB mais Hugetlb 1048576 kB; ce journal des sources non cohérent est conservé pour vérification.

# Guide de carte standard PCIe EP complet Rockchip: Connexion de puces, DMA, Mémoire et Acceptation

Source V3.2.0: 44 pages chinoises et 46 pages anglaises. Versions : RK3588 Linux 6.1/5.10, RT-Thread v5.1.x/v4.1.x; RK3568 Linux 6.1/5.10/4.19, RT-Thread v5.1.x/v4.1.x; RK1820 RT-Thread 5.1.x. RT-Thread est mis en œuvre uniquement du côté de RK PCIe EP. Il s'agit d'une référence de plate-forme: vérifier la capacité de PCIe EP, pins, puissance, horloges, BSP et noyau pour le panneau ArmSoM réel. Les résultats de performance et de compatibilité du fournisseur EVB ne sont pas des mesures ArmSoM. Aucune validation matérielle n'a été effectuée. Le chinois utilise des chiffres chinois; les autres langues utilisent des originaux anglais.

> Les sources restent à vérifier : R+2056B chevauche le R+2560B précédent dans la table BAR à petite mémoire ; loopback renvoie au speed_test README ; Windows CTRL+L est listé comme une opération de suspension ; Windows 10 2004, construire 19042.1052 et les significations de configuration équ doivent être vérifiées. Les paramètres de démarrage/signature sécurisés sont des instructions de développement historique, et non des opérations effectuées ici.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)

## 1. Aperçu de la carte EP {#1-overview-of-ep-card}

Le kit de développement standard de cartes PCIe EP RK est un ensemble complet de logiciels et de matériel pour le formulaire de produit "PCIe EP Card" de RK, basé sur le RK EP Card Demo Board (ci-après dénommé "EP Card"). Le kit de développement comprend principalement: Guide d'exploitation rapide pour EP Card EP Card Boot Scheme, PCIe-related hardware and software design development content, et OTA Basic Business of EP Card Business Exemples dans le cadre de base de EP Card Business

## 2. Spécifications de la carte EP {#2-ep-card-specifications}

### 2.1 Spécifications de base {#21-basic-specifications}

| Chip principal | Régime d'entraînement | Expansion de SMBus | Régime d'horloge indépendant |
| --- | --- | --- | --- |
| RK3568 | Prise en charge du démarrage Flash, Boot commun Ne prend pas en charge le démarrage PCIe | N | Soutiens SRNS Ne soutient pas SRIS |
| RK3588 | Prise en charge du démarrage Flash, Boot commun Ne prend pas en charge le démarrage PCIe | N | N |
| RK1820 | Prise en charge de démarrage Flash, démarrage commun, démarrage EP | Y | N |

Explication: Flash Boot comprend: Flash Boot - Intégred PCIe Bin et EP Boot software scheme Flash Boot - Integrated PCIe Bin software scheme Pour les systèmes de démarrage EP qui ne prennent pas en charge PCIe Boot, le protocole PCIe stipule que la carte EP doit entrer dans le mode de détection dans 20ms après la sortie de PERST#, suivi par la détection continue, la négociation et l'énumération par le RC, qui peut prendre jusqu'à 100ms. Par conséquent, pour améliorer la compatibilité lorsque la carte EP interfaces avec un RC général, il est recommandé de choisir SPI Flash comme stockage de démarrage pour obtenir le démarrage rapide, et SPI Ni est généralement recommandé comme stockage de démarrage.

### 2.2 Développement de logiciels {#22-software-development}

Le pack de développement de cartes EP est essentiellement un pack de démonstration de fonctionnalité de produit PCIe, et non une solution à guichet unique. Les clients doivent effectuer un développement secondaire sur les applications PCIe et les couches supérieures en fonction de cela.

### 2.3 Systèmes d'exploitation {#23-operating-systems}

Dispositifs EP: Les cartes EP sont compatibles avec les systèmes d'exploitation Linux, Android et RT-Thread. Dispositifs RC: les cartes EP compatibles avec les systèmes d'exploitation Linux pour les dispositifs RC ont été vérifiées sur des RC spécifiques. Les cartes EP compatibles avec les systèmes d'exploitation Windows pour les appareils RC ont été vérifiées sur des RC spécifiques, mais seules les fonctions de transmission de base ont été mises en œuvre. D'autres fonctions exigent que les clients se développent sur la base du pilote Linux.

### 2.4 Prescriptions relatives à l ' horloge {#24-clock-requirements}

Il est recommandé que la carte EP utilise un schéma d'horloge de référence homologue, c'est-à-dire que l'EP utilise l'horloge de référence 100M fournie par la fin RC. Pour les cartes EP qui utilisent des puces RK pour RC et EP et soutiennent des schémas d'horloge indépendants, adopter une horloge interne 100M pour RC&EP peut éliminer le besoin d'un générateur d'horloge externe et des puces tampons d'horloge.

### 2.5 ID du périphérique PCI {#25-pci-device-id}

L'ID par défaut pour les cartes EP RK PCIe est l'ID personnalisé de l'appareil RK. Pour les développeurs tiers, les exigences suivantes s'appliquent : Dispositifs à usage interne : Si l'appareil n'est utilisé que dans un environnement fermé, vous pouvez utiliser le VID existant de RK PCIe. Dispositifs externes : Si l'appareil est en vente ou à usage public, vous devez demander un VID de PCI-SIG vous-même.

### 2.6 Enveloppage à chaud {#26-hot-swapping}

La carte RK PCIe Endpoint ne supporte pas l'encapsulation à chaud.

### 2.7 Signalisations auxiliaires {#27-auxiliary-signals}

| Signal auxiliaire | Fonction | Solution EP standard | Solution d'alimentation indépendante RK Chip Interconnect |
| --- | --- | --- | --- |
| PRESNT# | N |  |  |
| PERST# | Entrée GPIO | Obligatoire, connecté à la remise en service du système, remise en état complète de la carte | Obligatoire, entrée GPIO, réinitialisation du logiciel, configuration dts reset-gpios; |
| CLKREQ# | FONCTION Entrée | Optionnel, utilisé pour étendre la gestion de l'alimentation électrique ASPM L1SS, non encore mis en œuvre mais recommandé de réserver, si aucune demande claire ne peut être laissée sans connexion | Optionnel, utilisé pour étendre la gestion de l'alimentation électrique ASPM L1SS, non encore mis en œuvre mais recommandé de réserver, si aucune demande claire ne peut être laissée sans connexion |
| JTAG | N |  |  |
| Métabolisme | N |  |  |
| - Oui. | Produit GPIO | Obligatoire, étendre la fonction de réveil du sommeil, non encore implémenté mais recommandé de réserver | Obligatoire, étendre la fonction de réveil du sommeil, configurer dts wake- gpios; |
| +3.3Vaux | N |  |  |

Explication : Le système d'alimentation indépendant d'interconnexion de puces RK comporte des scénarios où une extrémité tombe de l'énergie, il est recommandé de faire la protection IO pour éviter le risque d'injection de tension/courant quand une extrémité baisse de l'énergie et l'autre extrémité IO continue à sortir. Les broches avec la fonction GPIO ne doivent pas être configurées comme fonction PCIe dans pinctrl, supportent n'importe quelle broche, aucune restriction. Les signaux auxiliaires avec FUNCTION doivent sélectionner les broches fonctionnelles correspondantes. Schéma standard d'EP PERST# se connecte à la remise du système pour les exigences de remise en service complète de la carte : Le signal PERST# sert de dernier recours pour la remise physique d'EP du côté RC. Il y a des problèmes de compatibilité particuliers, par exemple : Le dénombrement RC est terminé et entre immédiatement L2 par PERST# reset, nécessitant une réinitialisation rapide. NOTE : Puisque le PERST du RC est un disque fort PP, et que le PMIC du EP est une broche OD, que le PERST du RC soit 3.3V ou 1.8V, il est nécessaire de conduire le RESET_L du côté EP par conversion de circuit.

### 2.8 Spécifications de fonctionnement {#28-performance-specifications}

Les utilisateurs devraient comprendre clairement les exigences de bande passante de transfert PCIe, la direction du flux de données (RC/EP unidirectionnel? bidirectionnel?), et s'il y a des flux de contrôle fragmentés/flux de données de blocs importants. Il est recommandé de : Lire la section « Performance mesurée » pour comprendre la performance limite supérieure du paquet de développement chips_connect : Lire la section « Performance \ Encyclopédie Test d'espace utilisateur - pcie_speed_test » pour comprendre la bande passante de transfert pour différentes tailles de blocs.

## 3. Guide d'exploitation de la carte EP {#3-ep-card-operation-guide}

### 3.1 Préparation à l'environnement {#31-environment-preparation}

La carte EP supporte la connexion avec le RC général et le RC RK, et cette section fournit une brève explication de la vérification fonctionnelle de base pour les deux scénarios.

#### 3.1.1 Environnement matériel {#311-hardware-environment}

RK3588 EP Board (Standard Card) Interface avec RK3588 RC Référence Hardware Environnement RC: RK3588-EVB1-V10 Connectez le câble d'alimentation, câble série, câble de téléchargement USB-Type-C, câble HDMI de sortie (connecté à HDMI_OUT0) EP: RK3588-EVB4-V11 RC fournit une alimentation directe, aucun câble d'alimentation séparé nécessaire, le branchement à chaud n'est pas pris en charge, se connecte avant l'alimentation sur le RC. RK3588 EP Board (Standard Card) Interface avec le RC général RC: PC EP: RK3588-EVB4-V11 RC fournit une alimentation directe, aucun câble d'alimentation séparé nécessaire, le branchement à chaud n'est pas pris en charge, se connecte avant l'alimentation sur le RC. RK3588 Chip Interconnection Système d'alimentation indépendant Environnement matériel de référence RC: RK3588-EVB1-V10 Connectez le câble d'alimentation, câble série, câble de téléchargement USB-Type-C, câble HDMI (connecté à HDMI_OUT0) EP: RK3588-EVB4-V12 La carte EP est alimentée de façon indépendante, R8114 et R2005 ne sont pas peuplées.

Il est nécessaire de connecter les signaux PERST#, WAKE# et de les utiliser comme GPIOS Connecter le câble d'alimentation, câble série, câble de téléchargement USB-to-Type-C

#### 3.1.2 Environnement logiciel {#312-software-environment}

Le chargeur, le système de démarrage, le système de démarrage et le système de fichiers requis par la puce peuvent être obtenus à partir du répertoire d'images du paquet de libération, où ces fichiers d'image sont situés. Flash Boot - Solution logicielle PCIe Bin intégrée Avec le tableau d'affichage de RK3588 EP comme exemple, les fichiers de démarrage sont affichés dans le tableau ci-dessous :

| Article | Nom du fichier | Descriptif |
| --- | --- | --- |
| RC (Non requis pour l'interface générale de CR) | rk3588-update-rc-evb7-v11.img | Flashé vers RC Flash |
| EP | rk3588-update-ep-evb4-v11.img | Flash sur EP Flash |

Remarque : Le fichier update.img comprend MiniLoaderAll.bin, uboot.img, boot.img, rootfs.img et d'autres fichiers. Flash Boot - Solution logicielle PCIe et EP Boot intégrée En prenant la carte EP RK3588 comme exemple, les fichiers de démarrage sont affichés dans le tableau ci-dessous:

| Article | Nom du fichier | Descriptif |
| --- | --- | --- |
| RC (Non requis pour l'interface générale de CR) | rk3588-update-rc-evb7-v11.img | Flashé vers RC Flash |
| EP | RK3588_MiniLoaderAll.bin | Flash sur EP Flash |
| EP | pcie_idb.img | Flash sur EP Flash |
| EP | normal_idb.img | Flash sur EP Flash |
| EP | uboot.img | Importé dans la mémoire EP DDR par RC via PCIE |
| EP | boot.img (y compris les noyaux+roots) | Importé dans la mémoire EP DDR par RC via PCIE |

Remarque : Pour télécharger le firmware vers EP via PCIE, veuillez consulter la section suivante sur les instructions de vérification fonctionnelle.

### 3.2 Vérification fonctionnelle {#32-functional-verification}

Le code type pour vérifier la fonctionnalité de PCIe EP se trouve dans le répertoire des exemples du paquet de diffusion SDK, y compris les codes types utilisés par EP et RC, le code de communication de message encapsulé et le code de communication de données encapsulé.

#### 3.2.1 RC Linux {#321-linux-rc}

Les fichiers et ressources nécessaires pour la vérification générale des fonctionnalités RC sont stockés dans le répertoire d'images et doivent être copiés manuellement sur la plateforme RC (seulement pour les plateformes X86). Les ressources RC RK sont directement emballées dans le répertoire racine du firmware sans opérations supplémentaires. Après avoir préparé l'environnement matériel et logiciel, les étapes pour effectuer une vérification complète des fonctionnalités PCIE sont les suivantes. Si vous n'avez pas besoin de télécharger le firmware sur la carte EP, vous pouvez sauter le premier point directement.

1. RC télécharge le firmware vers EP via PCIE Étape 1. Le taux de baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud b baud b baud baud baud baud baud baud b baud baud b b b b b b baud b bad baud baud baud baud baud baud baud baud baud baud b b b b b b b b b b b b baud baud baud baud baud b b b baud baud baud baud b b baud baud b b baud baud b b b b b b b b baud b baud b b b b b b b b b b b b b b b b b b b b baud b b b b b b b b b b b b b b b b b b b b b b b b b Après avoir connecté le port série, il imprimera en continu le journal suivant, indiquant que le lien PCIE entre EP et RC est réussi et attendant que RC transmette le firmware.

```text
U-Boot SPL 2017.09-g614fe864bf-dirty #xyp (Apr 20 2023 - 11:19:22)
RKEP: 191277 - Link ready! Waiting RC to download Firmware:
RKEP: 191723 - Download uboot.img  to BAR2+0
RKEP: 192068 - Download boot.img   to BAR2+0x400000
RKEP: 192466 - Send CMD_LOADER_RUN to BAR0+0x400
RKEP: 1092850 - Waiting for FW, CMD: 0
RKEP: 2093146 - Waiting for FW, CMD: 0
RKEP: 3093443 - Waiting for FW, CMD: 0
RKEP: 4093740 - Waiting for FW, CMD: 0
RKEP: 5094036 - Waiting for FW, CMD: 0
```

Remarque : Si la carte EP entre directement dans le système, cela signifie que le flash contient un firmware complet. Veuillez réécrire pcie_idb.img et normal_idb.img sous maskrom. Étape 2. Exécuter ./pcie_download_test_rc 0 ./uboot.img ./boot.img côté RC pour lancer le transfert de données entre RC et EP. Le firmware est déplacé vers l'adresse mémoire spécifiée de la carte EP via DMA, puis une instruction de démarrage est envoyée pour laisser démarrer EP via DDR. À ce moment, la carte EP va imprimer le journal de démarrage normal et entrer le système. Remarque : Si une exception survient lors de l'exécution de l'application sur le côté RC, veuillez vous référer à exemples/pcie_download_test/README pour résoudre le problème.

2. Vidéo Décodage Aperçu Exemple Étape 1. Le taux de baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud b baud b baud baud baud baud baud baud b baud baud b b b b b b baud b bad baud baud baud baud baud baud baud baud baud baud b b b b b b b b b b b b baud baud baud baud baud b b b baud baud baud baud b b baud baud b b baud baud b b b b b b b b baud b baud b b b b b b b b b b b b b b b b b b b b baud b b b b b b b b b b b b b b b b b b b b b b b b b Après avoir connecté le port série, lspci -vv \ .grep 356a et ls /dev/pcie-rkep* sur le côté RC montreront les dispositifs suivants, indiquant que la carte EP est reconnue et le pilote RC est chargé normalement.

```text
[root@RK3588:/userdata]# lspci -vvv |grep 356a
01:00.0 Processing accelerators: Rockchip Electronics Co., Ltd Device 356a (rev 01)
[root@RK3588:/userdata]# ls /dev/pcie-rkep*
/dev/pcie-rkep0000:01:00.0
```

Étape 2. Après que la carte EP entre normalement dans le système, le terminal va imprimer le journal suivant et être bloqué, en attendant que l'application RC démarre.

```text
00:00:05.330 I [cmp_pcie_ep: cc_cmp_pcie_device: 390] rk pcie version: v3.0.0 - 2024-12-11
00:00:05.330 D [chipscon: cc_kernel_api_prob: 398] open rkep: /dev/pcie_ep Success.
00:00:05.330 D [chipscon: cc_kernel_api_prob: 403] probe pcie_rkep, fd = 3
00:00:05.330 I [core_pcie_ep: cc_core_pcie_dev_i: 53] bar0 size=0x400000
00:00:05.330 I [core_pcie_ep: cc_core_pcie_dev_i: 53] bar2 size=0x4000000
00:00:05.330 I [core_pcie_ep: cc_core_pcie_dev_i: 53] bar4 size=0x100000
00:00:05.330 E [chipscon: cc_kernel_api_reso: 141] cc_kernel_api_resource_mmap mmap failed, size=0, err=Invalid argument
00:00:05.330 E [core_pcie_ep: cc_core_pcie_dev_i: 73] no bar1
00:00:05.330 E [chipscon: cc_kernel_api_reso: 141] cc_kernel_api_resource_mmap mmap failed, size=0, err=Invalid argument
00:00:05.330 E [core_pcie_ep: cc_core_pcie_dev_i: 86] no bar5
00:00:05.330 I [pcie_dma: cc_core_pcie_dma_i: 590]  - id=ffffffff
00:00:05.330 I [pcie_dma: cc_core_pcie_dma_i: 600]  - id=356a1d87
00:00:05.330 I [pcie_dma: cc_core_pcie_dma_i: 609]  - magic=524b4550, ver=1
......
00:00:05.331 D [cmp_pcie_ep: pcie_task_ep_msg_t: 264]  start
00:00:05.331 D [cmp_pcie_ep: stream_speed_threa: 352] stream_speed_thread tart
```

Étape 3. Consultez la section Configuration de la mémoire du calque utilisateur pour configurer la mémoire du système RC. Étape 4. Exécutez les instructions suivantes sur le RC pour compléter la poignée de main avec la carte EP et commencer le transfert de données entre eux. Général RC: ./pcie_video_test_rc ./output1.h264 36 704 576 0 1 RK RC: pcie_video_test_rc /root/output1.h264 36 704 576 0 1 À ce stade, l'appareil d'affichage du RC affichera une résolution de 1080P60, et vous pouvez voir 36 flux de décodage vidéo et la première fonctionnalité de détection humaine NN. Remarque : Les sorties latérales RC affichent les données à travers le cadre d'affichage DRM. Le RC RK le prend en charge par défaut; RC général exige l'installation du composant libdrm-dev et le passage à un autre terminal sans GUI en appuyant sur ctr+F3 avant d'exécuter la commande test. Étape 4. Si vous devez arrêter le programme Exemple, vous pouvez appuyer sur la touche Entrée dans l'application RC, qui enverra un message à la carte EP pour détruire l'entreprise concernée et quitter le programme; la carte EP détruira l'entreprise concernée et quittera le programme après avoir reçu le message. Un processus normal de sortie d'entreprise est nécessaire; autrement, l'entreprise de carte EP ne sortira pas, ce qui entraînera une exploitation anormale lors de la prochaine course. Remarque:

L'application EP side par défaut pour démarrer automatiquement et lancer la boucle au démarrage. Si vous devez exécuter d'autres programmes de test, vous devez commenter le test actuel dans le script de démarrage et ensuite redémarrer le RC et EP. Modifier /etc/init.d/S99_pcie_ep.sh et commenter le code suivant.

```text
while true;
do
    cd /
    pcie_video_test_ep 1
done &
```

#### 3.2.2 Windows RC {#322-windows-rc}

Windows RC fournit des pilotes qui ne prennent en charge que les systèmes sous Windows 10 version 2004. Les systèmes de version plus élevés nécessitent la construction d'un environnement de compilation de pilotes pour compiler les pilotes de leur propre chef. Consultez la section Environnement du pilote de Windows pour configurer l'environnement de test, en se concentrant uniquement sur la version système et les étapes d'application de signature du pilote invalidant. Après avoir confirmé l'environnement du système, insérer la carte EP et la puissance sur le PC. Vous pouvez voir le périphérique PCI dans Gestionnaire de périphériques, faites un clic droit sur le périphérique et sélectionnez "Mise à jour du pilote" -> "Parcourez mon ordinateur pour le logiciel du pilote" -> défini dans le répertoire du pilote fourni (Win-Driver-RC) -> Suivant pour installer le pilote. Après l'installation, vous pouvez voir le pilote Rockchip RC PCIE pour le périphérique carte rk35xx Accelerator dans le Gestionnaire de périphériques. Exécutez l'outil de test avec les privilèges de l'administrateur. L'outil est montré dans la figure ci-dessous, qui supporte actuellement le téléchargement de micrologiciels, les tests de vitesse et les tests de détection d'objets de décodage vidéo. Si l'outil signale une erreur, reportez-vous à la Section de traitement des problèmes courants.

![Figure technique originale, page 13](/assets/localized/figures/en/de376f90c20c23af3931.webp)

* Figure technique originale, page 13*

Après avoir préparé l'environnement matériel et logiciel, les étapes pour effectuer une vérification complète de la fonction PCIE sont les suivantes. Si vous n'avez pas besoin de télécharger le micrologiciel sur la carte EP, vous pouvez sauter le premier point directement.

1. RC téléchargements firmware vers EP via PCIE

Étape 1. Le taux de baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud b baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud baud b b b b baud baud baud baud baud baud baud baud baud baud b a b baud baud baud baud baud baud baud b b b baud baud baud baud b b b a baud b b b a baud b b b a baud baud baud baud baud baud b a baud b a baud b a b a b b b b a b Après avoir connecté le port série, il imprimera en continu le journal suivant, indiquant que le lien PCIE entre EP et RC est réussi et attendant que RC transmette le firmware.

```text
U-Boot SPL 2017.09-g614fe864bf-dirty #xyp (Apr 20 2023 - 11:19:22)
RKEP: 191277 - Link ready! Waiting RC to download Firmware:
RKEP: 191723 - Download uboot.img  to BAR2+0
RKEP: 192068 - Download boot.img   to BAR2+0x400000
RKEP: 192466 - Send CMD_LOADER_RUN to BAR0+0x400
RKEP: 1092850 - Waiting for FW, CMD: 0
RKEP: 2093146 - Waiting for FW, CMD: 0
RKEP: 3093443 - Waiting for FW, CMD: 0
RKEP: 4093740 - Waiting for FW, CMD: 0
RKEP: 5094036 - Waiting for FW, CMD: 0
```

Remarque : Si la carte EP entre directement dans le système, cela signifie que le flash contient un firmware complet. Veuillez réécrire pcie_idb.img et normal_idb.img dans le maskrom. Étape 2. Ouvrez l'outil pour charger uboot et boot firmware, puis cliquez sur le téléchargement du firmware. L'outil transférera le firmware à l'adresse de mémoire spécifiée de la carte EP via DMA et enverra ensuite une instruction de démarrage pour laisser le démarrage EP via DDR. À ce stade, la carte EP imprimera le journal de démarrage normal et entrera dans le système.

2. VidéoDécodage Aperçu Test Étape 1: Après que la carte EP entre normalement dans le système, le terminal va imprimer le journal suivant et être bloqué, en attendant que l'application RC démarre.

```text
00:00:05.330 I [cmp_pcie_ep: cc_cmp_pcie_device: 390] rk pcie version: v3.0.0 - 2024-12-11
00:00:05.330 D [chipscon: cc_kernel_api_prob: 398] open rkep: /dev/pcie_ep Success.
00:00:05.330 D [chipscon: cc_kernel_api_prob: 403] probe pcie_rkep, fd = 3
00:00:05.330 I [core_pcie_ep: cc_core_pcie_dev_i: 53] bar0 size=0x400000
00:00:05.330 I [core_pcie_ep: cc_core_pcie_dev_i: 53] bar2 size=0x4000000
00:00:05.330 I [core_pcie_ep: cc_core_pcie_dev_i: 53] bar4 size=0x100000
00:00:05.330 E [chipscon: cc_kernel_api_reso: 141] cc_kernel_api_resource_mmap mmap failed, size=0, err=Invalid argument
00:00:05.330 E [core_pcie_ep: cc_core_pcie_dev_i: 73] no bar1
00:00:05.330 E [chipscon: cc_kernel_api_reso: 141] cc_kernel_api_resource_mmap mmap failed, size=0, err=Invalid argument
00:00:05.330 E [core_pcie_ep: cc_core_pcie_dev_i: 86] no bar5
00:00:05.330 I [pcie_dma: cc_core_pcie_dma_i: 590]  - id=ffffffff
00:00:05.330 I [pcie_dma: cc_core_pcie_dma_i: 600]  - id=356a1d87
00:00:05.330 I [pcie_dma: cc_core_pcie_dma_i: 609]  - magic=524b4550, ver=1
......
00:00:05.331 D [cmp_pcie_ep: pcie_task_ep_msg_t: 264]  start
00:00:05.331 D [cmp_pcie_ep: stream_speed_threa: 352] stream_speed_thread tart
```

Étape 2: Copiez le clip de test dans le répertoire de l'outil et renommez-le en sortie1.h264 . L'outil actuel corrige le clip de test sous forme de flux brut h264. Définissez le temps de test, puis cliquez sur le bouton de test vidéo pour exécuter le test. Écran d'essai comme suit:

![Figure technique originale, page 15](/assets/localized/figures/en/4fde2f3591660b080af1.webp)

* Figure technique originale, page 15*

### 3.3 Exécution mesurée {#33-measured-performance}

Performance de transfert de PCIE EP

| EP | RC | Configuration matérielle | Scénario | Taux de transfert maximal |
| --- | --- | --- | --- | --- |
| RK3588 | RK3588 | Voie PCIE 3.0x4 | EP écrit des données à RC | 2.95GB/s |
|  |  |  | EP lit les données de RC | 1.8GB/s |
|  |  |  | EP Lecture simultanée/écriture avec RC | Chaque 1.6GB/s |
| RK3588 | RK3588 (Activer en utilisant RC DMA) | Voie PCIE 3.0x4 | EP écrit des données à RC | 2.95GB/s |
|  |  |  | EP lit les données de RC | 2.95GB/s |
|  |  |  | EP Lecture simultanée/écriture avec RC | Chaque 2.85GB/s |
|  | X86 | Voie PCIE 3.0x4 | EP écrit des données à RC | 2.9GB/s |
|  |  |  | EP lit les données de RC | 2.5GB/s |
|  |  |  | EP Lecture simultanée/écriture avec RC | Chaque 2.4GB/s |
|  | Fenêtres | Voie PCIE 3.0x4 | EP écrit des données à RC | 650MB/s |
|  |  |  | EP lit les données de RC | 700MB/s |
|  |  |  | EP Lecture simultanée/écriture avec RC | Chaque 320MB/s |

Les performances continueront d'être optimisées. Windows ne supporte pas actuellement les tests DMA de chaîne, et le taux de transfert est significativement affecté par la structure de la mémoire; des taux plus élevés sont obtenus avec de grands blocs de mémoire contiguë.

### 3.4 Compilation des échantillons {#34-compilation-of-samples}

Pour les instructions de compilation et d'utilisation de chaque échantillon, veuillez consulter des exemples/*/README .

## 4. Bases de données sur les cartes EP {#4-ep-card-business-basics}

### 4.1 Introduction du principe {#41-principle-introduction}

L'activité de carte EP consiste principalement à transférer les données sources et les données cibles traitées par le processeur via le lien PCIe entre l'amont et l'aval. Les principales ressources sont: RC Side Manipule PCIe périphériques EP via la bibliothèque standard open-source libpci. Compléter avec le pilote pcie-rkep : mappage BAR, recommandé comme méthode de transfert de flux de contrôle Transfert DMA, recommandé comme méthode de transfert de blocs de données Gérez les interruptions MSI, avec la couche utilisateur activement en attente d'une augmentation du taux de réponse, mais impliquant plusieurs poignées de mains, performance en temps réel est moyenne Interruptions ELBI Trigger Appliquez pour la mémoire DMA Support pour multiprocessus, comme soutenir le fonctionnement de plusieurs routines pcie_speed_test EP Side Compléter avec le pilote pcie_ep : Classe par défaut id 0x1200 (accélérateurs de traitement) BAR entrée en ligne de mappage d'espaces DMA transfert Envoyer des interruptions MSI Poignez les interruptions ELBI, avec la couche utilisateur en attente active d'une augmentation du taux de réponse, mais impliquant plusieurs poignées de mains, performance en temps réel est moyenne Support pour les ressources matérielles multi-threading telles que VDEC, VENC, RGA, GPU, NPU peuvent être appelés à la couche utilisateur via Rockit ou RKNN.

## 5. Introduction à la connexion des puces {#5-introduction-to-chips-connect}

### 5.1 Introduction du principe {#51-principle-introduction}

Le kit de développement Chips Connect est un kit de développement au niveau utilisateur basé sur la base de la carte EP business Foundation, fournissant principalement des références d'interface pour des fonctions couramment utilisées telles que RC, EP uplink et downlink transmission de données, et notifications de messages, tout en construisant des scénarios commerciaux typiques pour référence. BAR Allocation de l'espace (plates-formes communes) Pour les schémas généraux avec une allocation de mémoire suffisante, allocation de l'espace BAR pendant les phases SPL et Kernel:

| BAR Espace | Adresse de démarrage | Adresse finale | Fonction |
| --- | --- | --- | --- |
| BAR0 | 0 | 4KB | EP espace réservé, informations sur la version du pilote, état d'interruption, etc. |
|  | 12KB | 16KB | Informations de configuration liées à la fonction DEBUG. |
|  | 16KB | 128KB | Informations sur l'état du dispositif EP. |
|  | 128KB | 1M | Définition de l'utilisateur. |
|  | 1M | 4M | Interaction de commandement-cadre et gestion des buffs. |
| BAR1 (Dispositif de défaillance) | 0 | 1MB | Définition par l'utilisateur, comment activer se référer à la section " Configuration de la taille de la barre ". |
| BAR2 (Restaurant à barres BAR2/3) | 0 | 64MB | Utilisation de RC DMA. |
| BAR4 | 0 | 4MB | Zone de registre filaire, utilisée pour l'exploitation du DMA. |
| BAR5 (Dispositif de défaillance) | 0 | 1MB | Définition par l'utilisateur, comment activer se référer à la section " Configuration de la taille de la barre ". |

Explication : l'espace défini par l'utilisateur EP end BAR peut être utilisé pour l'expansion secondaire, le reste de l'espace BAR est l'espace requis pour le code d'entreprise, par exemple : BAR1 est désactivé par défaut, tout l'espace est défini par l'utilisateur et, lorsqu'il est activé, il est utilisé pour le flux de contrôle. BAR5 est désactivé par défaut, tout l'espace est défini par l'utilisateur et, lorsqu'il est activé, il est utilisé pour le flux de contrôle. L'adresse du processeur intégré EP end BAR est fixée par la " Configuration de cartographie de la barre " par défaut et prend en charge le réglage dynamique à la fin RC.

BAR Allocation de l'espace (plates-formes à mémoire restreinte) Pour les schémas spéciaux avec allocation de mémoire serrée, attribution de l'espace BAR pendant les étapes SPL et Kernel:

| BAR Espace | Adresse de démarrage | Adresse finale | Fonction |
| --- | --- | --- | --- |
| BAR0 | 0 | Réservé | Espace réservé, par défaut 0. |
|  | R | R+2048B | EP espace réservé, informations sur la version du pilote, état d'interruption, etc. |
|  | R+2048B | R+2560B | Informations de configuration liées à la fonction DEBUG. |
|  | R+2056B | R+3072B | Informations sur l'état du dispositif EP. |
|  | R+3072B | R+4KB | Définition de l'utilisateur. |
|  | R+4KB | R+64KB | Interaction de commandement-cadre et gestion des buffs. |
| BAR1 (Dispositif de défaillance) |  | 1MB | Définition par l'utilisateur, comment activer se référer à la section " Configuration de la taille de la barre ". |
| BAR2 (Restaurant à barres BAR2/3) | 0 | 64MB | Utilisation de RC DMA. |
| BAR4 | 0 | 4MB | Zone de registre filaire, utilisée pour l'exploitation du DMA. |
| BAR5 (Dispositif de défaillance) | 0 | 1MB | Définition par l'utilisateur, comment activer se référer à la section " Configuration de la taille de la barre ". |

Explication : Espace réservé : L'alignement minimal de BAR est 1MB et il est généralement nécessaire d'appliquer pour 1MB de mémoire pour la cartographie. Cependant, dans les environnements avec une mémoire serrée, le traitement réservé est autorisé, et l'entreprise de connexion de puces utilise la mémoire réservée. EP end BAR espace défini par l'utilisateur peut être utilisé pour l'expansion secondaire du développement, le reste de l'espace BAR est l'espace requis pour le code d'entreprise, par exemple : BAR1 est désactivé par défaut, tout l'espace est défini par l'utilisateur, et lorsqu'il est activé, il est utilisé pour le flux de contrôle. BAR5 est désactivé par défaut, tout l'espace est défini par l'utilisateur et lorsqu'il est activé, il est utilisé pour le flux de contrôle.

### 5.2 Architecture du système de transfert PCIe {#52-pcie-transfer-system-architecture}

Schéma de bloc du système PCIE RC et EP

![Figure technique originale, page 19](/assets/localized/figures/en/f60bbf1ac0885d264cf8.webp)

* Figure technique originale, page 19*

### 5.3 Structure de gestion et transfert des données du BUFF {#53-buff-management-structure-and-data-transfer}

Gestion du BUFF

![Figure technique originale, page 19](/assets/localized/figures/en/75d227be36faf1d3eedf.webp)

* Figure technique originale, page 19*

Voici une brève explication de la perspective du CR sur l'initialisation à un processus complet de lecture-écriture:

#### 5.3.1 Phase d'initialisation {#531-initialization-phase}

Deux tâches principales sont accomplies :

1. Initialiser le périphérique PCIe correspondant basé sur VENDOR_ID, DEVICE_ID et l'adresse du bus. En interne, cela est principalement obtenu en itérant à travers les périphériques PCIe du système via l'interface libpci et en maillant l'espace BAR vers la couche d'application. Il prend en charge l'appel de l'interface rk_pcie_device_init avec différents identifiants de périphérique pour initialiser l'appareil.

2. Appelez rk_pcie_task_create pour créer une tâche d'initialisation de la mémoire et de l'état BUFF. Le nombre et la taille des BUFF peuvent être définis par la structure pcie_task_attr_st. Les informations de configuration sont transmises au périphérique EP via l'espace BAR0 et attendent que le périphérique EP soit complet

initialisation. L'EP récupère le message de création de tâches via rk_pcie_get_task_msg et appelle ensuite l'initialisation de tâches, facilitant une interaction de configuration d'initialisation entre les deux côtés. L'application côté RC, basée sur les informations de configuration de compilation, sélectionne les méthodes Hugepage/RKEP/RKDRM pour attribuer la mémoire. Chaque périphérique de carte EP générera un noeud /dev/pcie-rkep* correspondant sur le côté RC et attribuera une mémoire large contiguë séparée (exige que la configuration correspondante soit activée). Après avoir reçu les informations de configuration, l'EP initialise le statut BUFF et appelle l'interface pour demander une mémoire physiquement contiguë, en soutenant les méthodes Hugepage/RKDRM pour l'allocation de la mémoire. L'information BUFF pour RC et EP est finalement attribuée à une zone spécifique de BAR0, qui est utilisée pour la gestion du statut BUFF.

```text
#define VENDOR_ID                   0x1d87
#define DEVICE_ID                   0x356a

struct pcie_dev_bus dev_bus;
int ret;
//获取系统匹配的PCI设备总线地址
ret = rk_pcie_get_pci_bus_addresses(VENDOR_ID, DEVICE_ID, &rc_ctx.dev_bus);
if (ret != 0) {
    printf("get pci bus address fail\n");
    return -1;
}

printf("ep dev max num : %d\n", rc_ctx.dev_bus.dev_max_num);
if (rc_ctx.dev_bus.dev_max_num == 0) {
    printf("no ep device, exit ... \n");
} else {
    rc_ctx.dev_attr.using_rc_dma = 0;
    rc_ctx.dev_attr.rc_dma_chn = 0;
    rc_ctx.dev_attr.enable_speed = 1;
    rc_ctx.dev_attr.vendor_id = VENDOR_ID;
    rc_ctx.dev_attr.device_id = DEVICE_ID;
    rc_ctx.dev_attr.use_dma_only_in_rc = 0;
    rc_ctx.dev_attr.mem_type = E_MEM_TYPE_HUGEPAGE;
    memcpy(rc_ctx.dev_attr.pci_bus_address, pci_bus_address, strlen(pci_bus_address));

    //选择第⼀个匹配设备初始化
    rc_ctx.rk_handle = rk_pcie_device_init(&rc_ctx.dev_attr);
    //获取EP设备模式
    rk_pcie_get_ep_mode(rc_ctx.rk_handle, &rc_ctx.devmode);
    printf("ep device init, dev mode: %d, submode: %d\n", rc_ctx.devmode.mode,
rc_ctx.devmode.submode);
}
```

#### 5.3.2 Envoi de données {#532-sending-data}

L'envoi des données peut se faire en trois étapes :

1. Vérifiez s'il y a un BUFFER disponible.

2. Obtenir le BUFFER disponible et y écrire les données.

3. Envoyer le BUFFER à l'autre extrémité. En prenant l'envoi d'un BUFFER comme exemple, initialiser la configuration send_buff_num = 5 indique qu'il peut y avoir au plus 5 envois BUFFER dans le système. L'expéditeur appelle l'interface pour obtenir un BUFFER disponible, et peut ensuite accéder à l'adresse physique et virtuelle du BUFFER, ainsi que la taille du BUFFER, par le biais des propriétés de la structure pcie_buff_node. Ensuite, les opérations commerciales peuvent être effectuées. Enfin, l'interface d'envoi est appelée à transmettre les données BUFFER à l'autre extrémité. À l'intérieur de l'interface d'envoi, il va d'abord vider le cache du BUFFER pour s'assurer que la mémoire physique contient les données les plus récentes, puis appeler l'interface DMA pour transférer les données à l'autre extrémité. La taille des données transférées par DMA est nœud->size , qui ne doit pas dépasser la taille du BUFFER. Remarque : Le BUFFER envoyé à l'autre extrémité doit être libéré par l'autre extrémité avant qu'il puisse être disponible à nouveau. Si l'autre extrémité ne le libère pas, le processus entier sera bloqué. rk_pcie_get_buff ne supporte pas temporairement le mode de blocage, il est donc nécessaire d'appeler le sommeil pour attendre en boucle.

```text
struct pcie_buff_node *node = rk_pcie_get_buff(rk_handle, E_SEND);
if(node) {
    node->size = rk_pcie_get_buff_max_size(rk_handle, E_SEND);
    //操作buff 写⼊数据
    rk_pcie_send_buff(ctx->rk_handle, node);
} else {
    usleep(1000);
}
```

RC Envoi de données au principe du PE :

![Figure technique originale, page 22](/docs/rockchip-pcie-ep-standard-card/assets/en-p022-vector-01.webp)

* Figure technique originale, page 22*

EP Envoi de données au RC Principe :

![Figure technique originale, page 23](/docs/rockchip-pcie-ep-standard-card/assets/en-p023-vector-02.webp)

* Figure technique originale, page 23*

#### 5.3.3 Réception des données {#533-receiving-data}

La réception des données peut se faire en trois étapes :

1. Vérifiez s'il y a un BUFFER disponible.

2. Acquérir le BUFFER disponible et lire les données.

3. Libérez le BUFFER. La réception et l'envoi de BUFFER ont des implémentations internes similaires. Le nombre de BUFFER dans le système est configuré en fonction de l'initialisation de recv_buff_num . Le comportement spécifique peut être référencé dans la section sur l'envoi de données. La taille des données disponibles dans le BUFFER est noeud->taille .

```text
struct pcie_buff_node *node = rk_pcie_get_buff(rk_handle, E_RECV);
if(node) {
    //操作buff 读取数据
    rk_pcie_release_buff(rk_handle, node);
} else {
    usleep(1000);
}
```

Principe de réception des données du PE :

![Figure technique originale, page 24](/docs/rockchip-pcie-ep-standard-card/assets/en-p024-vector-03.webp)

* Figure technique originale, page 24*

Principe de réception des données du RC :

![Figure technique originale, page 24](/docs/rockchip-pcie-ep-standard-card/assets/en-p024-vector-04.webp)

* Figure technique originale, page 24*

#### 5.3.4 Configuration du BUFF {#534-buff-configuration}

1. Configuration BUFF pour la transmission RC à EP Dans le scénario de décodage de la carte, la fin RC envoie des flux bruts à l'EP, avec un volume de données relativement faible par canal. Une taille BUFF de canal vidéo 4KB* peut être attribuée. Chaque flux vidéo transmet une taille de 4KB par transfert, garantissant que chaque transmission peut mettre à jour les données et que le volume de données n'est pas trop petit pour gaspiller la bande passante PCIe. Il est recommandé de configurer 3-5 BUFFs pour une utilisation par rotation. Au moins trois BUFF doivent être configurés; si un traitement supplémentaire est nécessaire pour le BUFF, le nombre de BUFF devrait être augmenté, sinon, cela causera un décrochage de la rotation et affectera le taux de transmission. La transmission multifilière peut augmenter de façon appropriée le nombre de BUFF.

2. Configuration BUFF pour la transmission EP-RC. Les données envoyées par EP à RC sont généralement des données décodées, qui sont généralement plus grandes, comme une seule image de 1080p décodée en YUV422 les données étant d'environ 3MB dans la taille. Un BUFF unique peut être configuré pour être 3MB-6MB en taille, transmettant 1 ou 2 canaux de données décodées par transfert. Comme plusieurs BUFF sont nécessaires pour la rotation, un BUFF unique ne devrait pas être configuré trop grand pour éviter d'occuper trop d'espace mémoire.

### 5.4 Configuration de la mémoire au niveau de l'utilisateur {#54-user-level-memory-configuration}

Les deux RC et EP supportent diverses méthodes d'allocation de mémoire: côté RC:

1. Attribution de mémoire via le pilote pcie-rkep, SDK l'obtient par mappage mmap. Activer la configuration : CONFIG_PCIE_FUNC_RKEP_USERPAGES=y (désactivé par défaut) Modifier la taille de la mémoire : Modifier la macro RKEP_USER_MEM_SIZE dans le pilote pcie-rkep.c (par défaut est 64M)

2. Attribution de mémoire par l'intermédiaire d'HugePages. (Méthode recommandée)

3. L'attribution de mémoire par l'intermédiaire du pilote DRM, nécessitant une pré-allocation de CMA dans les dts. Modifier la taille de la mémoire DMA dans l'arborescence des périphériques: arch/arm64/boot/dts/rockchip/rk3588-linux.dtsi

```text
@@ -71,7 +71,7 @@ reserved-memory {
cma {
    compatible = "shared-dma-pool";
    reusable;
    reg = <0x0 0x50000000 0x0 0x10000000>; //从地址0x50000000开始256MB⼤⼩
    linux,cma-default;
};
```

4. Méthode de Dummy, où le tampon de données est géré par l'utilisateur, et le framework ne gère le nœud de rotation que sans attribuer le tampon de données. Actuellement, ne prend en charge que les systèmes Windows. Côté EP:

1. L'attribution de mémoire par l'intermédiaire du pilote DRM, nécessitant une pré-allocation de CMA dans les dts. Modifier la taille de la mémoire DMA dans l'arborescence des périphériques: arch/arm64/boot/dts/rockchip/rk3588-linux.dtsi

```text
@@ -71,7 +71,7 @@ reserved-memory {
cma {
    compatible = "shared-dma-pool";
    reusable;
    reg = <0x0 0x50000000 0x0 0x10000000>; //从地址0x50000000开始256MB⼤⼩
    linux,cma-default;
};
```

2. Attribution de mémoire par le biais de PagesHuge. (Méthode recommandée) Différentes méthodes d'attribution de mémoire peuvent être spécifiées par des attributs lors de l'initialisation des tâches. Côté RC : E_MEM_TYPE_HUGEPAGE / E_MEM_TYPE_RKDRM / E_MEM_TYPE_RKEP Côté EP : E_MEM_TYPE_HUGEPAGE / E_MEM_TYPE_RKDRM Note : L'allocation à l'aide de PagesHuge nécessite une configuration système, qui peut être configurée en se référant à la section PageHuge.

### 5.5 Avantages du pilote au niveau de l'utilisateur {#55-advantages-of-user-level-driver}

La principale considération pour élever le pilote de service de transfert de données PCIe au niveau utilisateur est de faciliter l'utilisation et d'optimiser les performances. Aspects d'utilisation : Basé sur le pilote de périphérique PCIe, il facilite la portabilité sur différentes plateformes ; Facilite l'intégration directe avec les applications, permettant des appels directs à l'interface rockit fournie par RK ou aux interfaces gstreamer tierces, etc. ; En termes d'optimisation des performances par rapport aux pilotes d'interface noyau, le pilote de couche d'application offre principalement les avantages suivants : Remplace les interruptions par un sondage pour réduire le passage du mode CPU par des interruptions fréquentes ; Réduit le passage du mode CPU par des transitions noyau et espace utilisateur ; Il est recommandé de se lier à un processeur spécifique pour réduire le passage du multi-cœur ; Élimine le passage du volume de la copie mémoire entre l'espace noyau et l'espace utilisateur, obtenant une copie zéro ; Utilise le système Huge Page pour réduire le manque de cache TLB.

### 5.6 Extension de plusieurs applications indépendantes au niveau de l'utilisateur {#56-extending-multiple-independent-applications-at-the-user-level}

RK chips_connect La base d'applications au niveau des utilisateurs est basée sur la tâche : les tâches sont indépendantes les unes des autres les messages des utilisateurs RC sont indépendants, RC Task supporte le développement multiprocessus Les messages des utilisateurs EP sont gérés uniformément, EP Task ne supporte pas les multiprocessus La multi-processus est prise en charge dans un ID de tâche est attribué selon le principe du premier arrivé, premier servi et ne peut pas spécifier un ID spécifique Comme l'application de référence par défaut n'est pas liée à la tâche et à d'autres ressources, il n'est pas possible de mettre en œuvre plusieurs applications indépendantes en parallèle. Il est recommandé d'étendre plusieurs applications indépendantes en fonction des messages des utilisateurs avec les ID de l'application et la propriété des tâches. Par exemple, RK RT-Thread chips_connect solution multi-applications:

1. Définir les règles de message utilisateur, ajouter la gestion de l'application :

```text
struct task_user_cmd_st {
    unsigned int app_id;
    unsigned int cmd;
    unsigned char data[4];
};
```

2. L'application EP enregistre l'application, unique app_id

3. RC envoie des messages, un unique app_id

4. Le programme principal d'EP déclenche les rappels de messages d'application basés sur app_id

5. Les messages de demande d'EP, y compris la demande/renonciation de la tâche

![Figure technique originale, page 27](/docs/rockchip-pcie-ep-standard-card/assets/en-p027-vector-05.webp)

* Figure technique originale, page 27*

## 6. Configuration de connexion des puces {#6-chips-connect-configuration}

### 6.1 Pilote de périphérique de niveau utilisateur de carte EP {#61-ep-card-user-level-device-driver}

Le pilote de périphérique de niveau utilisateur de carte EP se réfère au pilote de fonction EP qui fonctionne du côté RC, y compris les modules du noyau et les apps de niveau utilisateur.

#### 6.1.1 Mode d'utilisation du RCR-DMA {#611-using-rc-dma-mode}

Le mode Using-RC-DMA fonctionne exclusivement lorsque la carte EP est connectée aux périphériques RK RC, ce qui permet de maximiser la bande passante PCIe. Par défaut, seul le DMA côté EP est utilisé. Le principe du mode Using-RC-DMA est de tirer parti du DMA côté RC aussi bien. Lorsque le EP écrit des données au RC, il fait appel au DMA du EP; lorsque le RC écrit des données au EP, il fait appel au DMA du RC, sans interférence. Le DMA côté RC se limite au transfert de données vers des espaces physiques qui ont une cartographie de mémoire à BAR. Par conséquent, BAR2 est alloué pour l'utilisation du DMA RC. La taille par défaut est de 64M, qui peut être modifiée dans la configuration des dts côté EP. Cette mémoire est utilisée uniquement lorsque le RC écrit des données au EP, en particulier pendant la phase d'initialisation lorsque le send_buff_size est configuré, et elle ne doit pas être inférieure à send_buff_size . Activer le mode Aucune modification n'est requise pour les pilotes de périphériques RC et EP; seule la configuration des paramètres pendant la phase d'initialisation de l'application RC de couche supérieure est nécessaire.

```text
dev_attr.using_rc_dma = 1; //使⽤RC DMA
dev_attr.rc_dma_chn = 1; //通道1，⽀持0/1
```

Après avoir réussi, le LOG suivant peut être observé dans l'application RC:

```text
rk pcie version: v2.0.0 - 202300927
using rc dma: 1, chn: 1   //使能RC DMA，通道1
open rkrmd: /dev/pcie-rkep-0000:01:00.0 Success.
```

Lorsque l'application EP crée une tâche, le LOG suivant s'affiche :

```text
task create id: 1
using rc dma: 1
```

Configuration recommandée Scénario EP unique : Il est recommandé d'activer using_rc_dma et de le configurer sur Channel 0. Scénarios EP multiples : Il est recommandé de désactiver using_rc_dma, en utilisant le DMA propre à l'EP pour transférer des données, qui peuvent maintenir un taux de transmission à peu près égal pour chaque EP.

## 7. Scénarios commerciaux typiques de jetons Connect {#7-typical-business-scenarios-of-chips-connect}

### 7.1 Carte d'accélération vidéo EP {#71-ep-video-acceleration-card}

La carte d'accélération vidéo transfère le flux vidéo de RC à EP via le bus PCIE pour le décodage et le traitement, puis la transmet à la puce principale pour l'affichage via le bus PCIE. Le traitement de base des flux de données est illustré dans la figure ci-dessous:

![Figure technique originale, page 29](/assets/localized/figures/en/278cd2d99a70ed3a32c6.webp)

* Figure technique originale, page 29*

L'expéditeur de flux obtient d'abord les données de flux du flux vidéo, les copie dans le tampon de flux d'envoi préparé, puis envoie les données de flux au tampon de flux recv sur la fin opposée de PCIE par l'intermédiaire de PCIE DMA. L'extrémité opposée extrait ensuite le flux et le traite par VDEC en VPSS, qui produit deux flux de données. Un flux est envoyé au GPU pour synthèse, et l'autre flux est envoyé à RKNN pour traitement. Les données synthétisées sont copiées dans le tampon de flux d'envoi préparé, puis les données sont envoyées au tampon de flux recv sur la fin opposée du PCIE par l'intermédiaire du PCIE DMA. La fin opposée extrait les données et les envoie au module VO pour affichage. Le SDK a implémenté les tampons de flux pour l'expéditeur et le récepteur, qui peuvent être utilisés en configurant les paramètres pendant la phase d'initialisation. Les utilisateurs doivent se concentrer uniquement sur le processus opérationnel.

## 8. Les puces relient les critères d'acceptation {#8-chips-connect-acceptance-criteria}

Il est recommandé de suivre le processus ci-dessous pour confirmer que les processus logiciels, matériels et de base fonctionnent correctement lors de l'utilisation du kit de développement PCIe EP pour la première fois, avant de commencer le développement personnalisé de fonctionnalités.

### 8.1 Liste des paquets de développement {#81-development-package-list}

Structure du répertoire Introduction

```text
.
├── bootloader                    # pcie ep bootloader源码⼯程
├── build                         # build编译脚本
├── core
│   ├── api                       # sdk对外api，包含rc和ep
│   └── component                 # pcie组件，主要是负责buf管理，消息通知等
│   └── framework                 # 框架层，主要负责和OS交互，对上提供系统能⼒以及PCIE功能
├── docs                          # PCIE EP SDK⽂档介绍
├── examples
│   ├── pcie_camera_test          # EP卡典型业务，抓取EP Camera数据数据处理，仅android端使⽤
│   ├── pcie_speed_test           # EP卡典型业务，PCIE传输速率测试Demo
│   └── pcie_video_test           # EP卡典型业务，视频卡Demo
│   └── pcie_download_test        # EP卡RC下载固件启动⽅案Demo
│   └── pcie_auto_test            # EP卡功能⾃动化测试Demo
│   └── windows                   # EP卡Windows测试Demo
└── images                        # 功能验证固件
└── patch*                        # 补丁⽬录
└── third-party                   # 第三⽅依赖
```



Introduction aux principaux répertoires du paquet développement: Le répertoire noyau/cadre implémente les fonctions de base, y compris la gestion de l'allocation de mémoire, les fonctions de journalisation, linked_list, DMA, PCIe CONFIG et d'autres composants communs RC et EP. framework/core/pcie: Implémente le transfert DMA, responsable de l'interaction avec la configuration puce DMA. framework/core/mem: Implémente l'allocation et la libération de mémoire sous différentes configurations. framework/osal: Encapsule la mise en œuvre des interfaces OS, blindage les différences entre différents OS de la couche supérieure. framework/base: Implémente les structures de données de base, telles que les listes liées, les files d'attente, etc. Le répertoire noyau/composant encapsule la mise en œuvre des interfaces RC et EP, met en œuvre en interne la gestion buf, la notification de messages, le transfert de données, etc., et fournit des API spécifiques pour le développement sans appeler par le système d'exploitation. Ce répertoire se compose de trois parties : ep_pcie : Responsable de la gestion de buf, de la notification de message et des implémentations liées au transfert de données pour la partie EP de PCIe. rc_pcie : Responsable de la gestion de buf, de la notification de message et des implémentations liées au transfert de données pour la partie RC de PCIe. cc_pcie_type.h et cc_cmp_pcie_type.h : Fournir des structures de données unifiées et des types de données pour la communication externe entre RC et EP. Le répertoire core/api encapsule l'implémentation de différentes couches d'interface utilisateur système, fournissant des API spécifiques pour le développement utilisateur. Ce répertoire se compose de quatre parties : ep: RK EP n'a besoin que de prendre en charge l'environnement de bras, donc cette partie encapsule uniquement l'interface composant/ep_pcie sans mettre en œuvre une logique supplémentaire. rc/windows: Le système Windows est développé à l'aide de formulaires de pilote, fournissant des appels ioctl pour les utilisateurs. rc/autres: D'autres systèmes en dehors de Windows n'ont pas besoin d'utiliser le développement de pilotes, donc cette partie encapsule uniquement l'interface composant/rc_pcie sans mettre en œuvre une logique supplémentaire.

build: Le répertoire implémente la compilation et la construction du SDK, supportant Linux, Android et Windows. docs: Documentation standard du tableau EP. exemples: Fournit différents échantillons de test, exemples d'introduction et instructions d'exploitation. Veuillez vous référer au README dans le répertoire correspondant. images: Le répertoire contient le firmware et des échantillons qui peuvent être directement utilisés pour les tests fonctionnels de base. patch*: Patches correspondant au paquet SDK, supportant les systèmes Linux et Android. Les instructions de patch peuvent être trouvées dans patch*/README .

### 8.2 Mise à jour des lots Efficacité d'un clic pour le code source «Mise à jour» {#82-patch-update-one-click-effectiveness-for-update-package-source-code}

Tester la version de pilote de carte Objectif Standard, en supportant l'ajout d'un clic de correctifs dans le répertoire « Mise à jour du paquet ». Méthode d'essai RK3588:

```text
./ep_patch.sh release patch-kernel5.10/更新包 ./path-to-dst/
```

RK3568:

```text
./ep_patch.sh release patch-kernel4.19/更新包 ./path-to-dst/
```

Notes supplémentaires: Génération de paquets patch:

```text
./ep_patch.sh release ./.. patch-kernel5.10/更新包
cd ./../kernel/
git checkout develop-4.19
cd -
./ep_patch.sh kernel ./.. patch-kernel4.19/更新包
```

### 8.3 Informations sur le registre des clés fonctionnelles {#83-functional-key-log-information}

#### 8.3.1 Informations clés concernant les ressources humaines du côté RC {#831-key-lspci-information-on-rc-side}

Confirmez les informations suivantes : barre est activée et correctement allouée

MSI est activé et correctement attribué LnkCap, Gen3x4 support, ASPM non supporté LnkSta, Gen3x4 état Kernel pilote en utilisation: pcie-rkep Exemple de journal:

```text
01:00.0 Class 1200: Device 1d87:356a (rev 01)
        Control: I/O- Mem+ BusMaster+ SpecCycle- MemWINV- VGASnoop- ParErr- Stepping- SERR-
FastB2B- DisINTx+
        Status: Cap+ 66MHz- UDF- FastB2B- ParErr- DEVSEL=fast >TAbort- <TAbort- <MAbort-
>SERR- <PERR- INTx-
        Latency: 0
        Interrupt: pin A routed to IRQ 157
        Region 0: Memory at f0400000 (32-bit, non-prefetchable) [size=4M]
        Region 2: Memory at 900000000 (64-bit, prefetchable) [size=64M]
        Region 4: Memory at f0200000 (32-bit, non-prefetchable) [size=1M]
        Capabilities: [40] Power Management version 3
                Flags: PMEClk- DSI- D1+ D2+ AuxCurrent=375mA PME(D0+,D1+,D2-,D3hot+,D3cold-)
                Status: D0 NoSoftRst+ PME-Enable- DSel=0 DScale=0 PME-
        Capabilities: [50] MSI: Enable+ Count=4/32 Maskable+ 64bit+
                Address: 00000000fe670040  Data: 0000
                Masking: fffffff0  Pending: 00000000
        Capabilities: [70] Express (v2) Endpoint, MSI 08
                DevCap: MaxPayload 256 bytes, PhantFunc 0, Latency L0s unlimited, L1
unlimited
                        ExtTag+ AttnBtn- AttnInd- PwrInd- RBE+ FLReset- SlotPowerLimit
0.000W
                DevCtl: Report errors: Correctable- Non-Fatal- Fatal- Unsupported-
                        RlxdOrd+ ExtTag+ PhantFunc- AuxPwr- NoSnoop-
                        MaxPayload 256 bytes, MaxReadReq 256 bytes
                DevSta: CorrErr- UncorrErr- FatalErr- UnsuppReq- AuxPwr- TransPend-
                LnkCap: Port #0, Speed 8GT/s, Width x4, ASPM not supported, Exit Latency L0s
<4us, L1 <16us
                        ClockPM- Surprise- LLActRep- BwNot- ASPMOptComp+
```

```text
                LnkCtl: ASPM Disabled; RCB 64 bytes Disabled- CommClk-
                        ExtSynch- ClockPM- AutWidDis- BWInt- AutBWInt-
                LnkSta: Speed 8GT/s, Width x4, TrErr- Train- SlotClk+ DLActive- BWMgmt-
ABWMgmt-
                DevCap2: Completion Timeout: Not Supported, TimeoutDis+, LTR+, OBFF Via
message/WAKE#
                DevCtl2: Completion Timeout: 50us to 50ms, TimeoutDis-, LTR+, OBFF Disabled
                LnkCtl2: Target Link Speed: 8GT/s, EnterCompliance- SpeedDis-
                         Transmit Margin: Normal Operating Range, EnterModifiedCompliance-
ComplianceSOS-
                         Compliance De-emphasis: -6dB
                LnkSta2: Current De-emphasis Level: -6dB, EqualizationComplete+,
EqualizationPhase1+
                         EqualizationPhase2+, EqualizationPhase3+, LinkEqualizationRequest-
        Capabilities: [b0] MSI-X: Enable- Count=128 Masked-
                Vector table: BAR=4 offset=00020000
                PBA: BAR=4 offset=00028000
        Capabilities: [100 v2] Advanced Error Reporting
                UESta:  DLP- SDES- TLP- FCP- CmpltTO- CmpltAbrt- UnxCmplt- RxOF- MalfTLP-
ECRC- UnsupReq- ACSViol-
                UEMsk:  DLP- SDES- TLP- FCP- CmpltTO- CmpltAbrt- UnxCmplt- RxOF- MalfTLP-
ECRC- UnsupReq- ACSViol-
                UESvrt: DLP+ SDES+ TLP- FCP+ CmpltTO- CmpltAbrt- UnxCmplt- RxOF+ MalfTLP+
ECRC- UnsupReq- ACSViol-
                CESta:  RxErr- BadTLP- BadDLLP- Rollover- Timeout- NonFatalErr-
                CEMsk:  RxErr- BadTLP- BadDLLP- Rollover- Timeout- NonFatalErr+
                AERCap: First Error Pointer: 00, GenCap+ CGenEn- ChkCap+ ChkEn-
        Capabilities: [148 v1] #19
        Capabilities: [168 v1] Address Translation Service (ATS)
                ATSCap: Invalidate Queue Depth: 00
                ATSCtl: Enable-, Smallest Translation Unit: 00
        Capabilities: [178 v1] Page Request Interface (PRI)
                PRICtl: Enable- Reset-
                PRISta: RF- UPRGI- Stopped+
                Page Request Capacity: 00000001, Page Request Allocation: 00000000
        Capabilities: [188 v1] Latency Tolerance Reporting
                Max snoop latency: 0ns
                Max no snoop latency: 0ns
        Capabilities: [190 v1] L1 PM Substates
                L1SubCap: PCI-PM_L1.2+ PCI-PM_L1.1+ ASPM_L1.2+ ASPM_L1.1+ L1_PM_Substates+
                          PortCommonModeRestoreTime=10us PortTPowerOnTime=10us
        Capabilities: [1a0 v1] #16
        Capabilities: [1d0 v1] Vendor Specific Information: ID=0002 Rev=4 Len=100 <?>
        Capabilities: [2d0 v1] Vendor Specific Information: ID=0006 Rev=0 Len=018 <?>
        Capabilities: [2e8 v1] #15
        Kernel driver in use: pcie-rkep
```

#### 8.3.2 Log de démarrage côté EP spl.bin {#832-ep-side-splbin-boot-log}

Vérifier les informations suivantes : Phase de noyau imprime "déjà linkup" Exemple de journal :

```text
... #spl关键打印

U-Boot SPL board init
RKEP: Init PCIe EP
RKEP: 188259 - PHY Mode 0x4
RKEP: 189537 - RKEP: GRF:904=7, a04=7...
RKEP: 190138 - RKEP: GRF:904=7, a04=f...
RKEP: 190487 - RKEP: GRF:904=f, a04=f...
RKEP: 190827 - RefClock in common clock_mode
RKEP: 200593 - BAR0: 0x3c000000
RKEP: 200864 - BAR2: 0x010000000
RKEP: 201247 - init PCIe fast Link up
RKEP: 218243 - Link up 230011
RKEP: 259699 - Done

... #内核关键打印

[00-06-34.831][    3.148198] rk-pcie-ep fe150000.pcie: bar0: assigned [0x3c000000-3c3fffff]
[00-06-34.834][    3.149015] rk-pcie-ep fe150000.pcie: bar2: assigned [0x40000000-43ffffff]
[00-06-34.834][    3.149027] rk-pcie-ep fe150000.pcie: no vpcie3v3 regulator found
[00-06-34.837][    3.149046] rk-pcie-ep fe150000.pcie: already linkup
[00-06-34.837][    3.149320] rk-pcie-ep fe150000.pcie: register misc device pcie_ep
```



#### 8.3.3 Log de démarrage EP Fin PCIe.bin {#833-ep-end-pciebin-boot-log}

Confirmez les informations suivantes : Enregistrez le temps de fonctionnement de pcie.bin

| Version | Durée |
| --- | --- |
| V1.00 | 360ms |

SPL impressions de phase "déjà link up" Impressions de phase de noyau "déjà linkup" Exemple de journal :

```text
#pcie.bin关键打印
PCIe_EP Release Time: Jan  2 2025 V2.20
Gen3x4
```

```text
phyMode4
HW
controlelr initialed
GRF:904=0007, a04=0007...
GRF:904=004F, a04=004F...
phy locked
phy initialed
vid=0x1D87 did=0x356A
ms=000C
Linking, ltssm:
00000001
00000002
00000007
00210022
00210023
00230011
Link up
rst_fun1
Link stable, ltssm
00230011
out

... #spl关键打印

U-Boot SPL board init
RKEP: Init PCIe EP
RKEP: already link up

... #内核关键打印

[00-06-34.831][    3.148198] rk-pcie-ep fe150000.pcie: bar0: assigned [0x3c000000-3c3fffff]
[00-06-34.834][    3.149015] rk-pcie-ep fe150000.pcie: bar2: assigned [0x40000000-43ffffff]
[00-06-34.834][    3.149027] rk-pcie-ep fe150000.pcie: no vpcie3v3 regulator found
[00-06-34.837][    3.149046] rk-pcie-ep fe150000.pcie: already linkup
[00-06-34.837][    3.149320] rk-pcie-ep fe150000.pcie: register misc device pcie_ep
```

### 8.4 Brûlure du micrologiciel de fonctionnalité {#84-functionality-firmware-burning}

Veuillez vous référer à la section « Interface de carte unique EP Universal RC » pour confirmer s'il s'agit d'un formulaire de produit qui nécessite un démarrage rapide, et confirmer la solution de stockage utilisée et effectuer la vérification de gravure de mise à niveau PC correspondante, notamment : Boot EP de stockage double pour mémoire unique Pour plus d'informations, reportez-vous à la section « Compilation de micrologiciels de cartes EP ».

### 8.5 Démo de test utilisateur-espace de performance - PCIe Speed Test {#85-performance-user-space-test-demo---pcie-speed-test}

#### 8.5.1 Objectifs des essais {#851-testing-objectives}

Vérifier les fondamentaux opérationnels, qui comprennent principalement : le transfert par fil DMA à EP du côté RC, le taux de transfert DMA et le transfert bidirectionnel DMA local DMA au RC du côté RC, le taux de transfert DMA et la cartographie bidirectionnelle DMA transfert BAR, l'accès normal ELBI fonctionne normalement, supportant RC pour déclencher des notifications d'interruption à EP MSI fonctionne normalement, supportant EP pour déclencher des notifications d'interruption d'événement à RC En fonction des exigences, vérifier : Si un RC RK soutenu par DMA est sélectionné, il supporte le transfert DMA local à EP du côté RC, et le taux de transfert DMA Firmware téléchargement

#### 8.5.2 Méthode d ' essai {#852-testing-method}

Pour des renseignements détaillés, veuillez consulter les exemples de documents/pcie_speed_test/README.md.

#### 8.5.3 Résultats des essais RK3588 Gen3x4 {#853-rk3588-gen3x4-test-results}

Équipement d'essai RC: RK3588-EVB1-LP4X-V10 PCIe 3.0 4 voies avec noyau principal à 2,4G et noyau auxiliaire à 1,8G, CPU/Dram réglé à haute fréquence EP: RK3588-EVB4-LP4X-V10 PCIe 3.0 4 voies avec noyau principal à 2,4G et cœur auxiliaire à 1,8G, CPU/Dram réglé à haute fréquence EP standard Version Rockchip_PCIE_EP_Standard_Card_20231215.tar.gz Paramètres d'essai: Utilisation du moteur EP DMA task_num = 1 Résultats d'essai

| Taille de la DMA | 64B | 256B | 4K | 64KB | 1MB | 4MB |
| --- | --- | --- | --- | --- | --- | --- |
| RC Read (DMA écrire) | 0.16MB/S | 0.65MB/S | 10.4MB/S | 165.8MB/S | 1898.7MB/S | 3271.3MB/s |
| RC écrire (DMA Read) | 0.17MB/S | 0.73MB/S | 11.0MB/S | 171.1MB/S | 1630.6MB/S | 1735.6MB/s |

Explication : Si le test est initié par RC et utilise le moteur EP DMA par défaut, le test d'écriture est effectivement une lecture EP DMA, et le test de lecture est effectivement une écriture EP DMA. Plus la granularité du test est faible, plus le programme est impliqué, ce qui entraîne une performance plus faible, mais les performances globales peuvent être améliorées en utilisant multi-threading.

#### 8.5.4 Résultats des essais RK3588 Gen2x1 {#854-rk3588-gen2x1-test-results}

Équipement d'essai RC: RK3588-EVB1-LP4X-V10 PCIe 3.0 4 voies avec 2,4G pour le noyau principal et 1,8G pour le petit noyau. EP: RK3588-EVB4-LP4X-V10 PCIe 3.0 4 voies (réduites à la voie Gen2 1) avec 2,4G pour le noyau principal et 1,8G pour le petit noyau. Paramètres d'essai standard de la version EP Rockchip_PCIE_EP_Standard_Card_20231215.tar.gz :

Utilisation du moteur EP DMA task_num = 1 Résultats d'essai

| Taille de la DMA | 64B | 256B | 4K | 64KB | 1MB | 4MB |
| --- | --- | --- | --- | --- | --- | --- |
| Écrire | 0.16MB/S | 0.64MB/S | 10.2MB/S | 147.6MB/S | 394.0MB/S | 396.2MB/s |
| Lire | 0.17MB/S | 0.70MB/S | 11.0MB/S | 149.2MB/S | 384.0MB/S | 384.1MB/s |

Explication : Si le test est initié par RC et utilise le moteur EP DMA par défaut, le test d'écriture correspond en fait à la lecture EP DMA, et le test de lecture correspond en fait à l'écriture EP DMA. Plus la granularité du test est faible, plus il y a de programmation, ce qui entraîne une moindre performance, mais les performances globales peuvent être améliorées grâce à l'utilisation de multi-threading.

#### 8.5.5 Résultats des essais RK1820 Gen2x1 {#855-rk1820-gen2x1-test-results}

Équipement d'essai RC: RK3588-EVB1-LP4X-V10 PCIe 3.0 4 voies, gros noyau 2.4G, petit noyau 1.8G EP: RK1820 PCIe 2.0 1 voie Version EP standard RC - Rockchip_PCIE_EP_Standard_Card_20250523_V3.1.0.tar.gz EP - RK RT-Thread SDK develop-v5.1.x branche Paramètres d'essai: Utilisation du moteur EP DMA task_num = 1 RK1820 DRAM Mémoire Résultats

| Taille de la DMA | 64B | 256B | 4K | 8K | 64KB | 512KB |
| --- | --- | --- | --- | --- | --- | --- |
| RC écrire (EP DMA lire) | 3MB/S | 10MB/S | 136MB/S | 188MB/s | 303MB/s | 317MB/s |
| RC Read (EP DMA écrire) | 3MB/S | 11MB/S | 143MB/S | 237MB/S | 363MB/s | 382MB/s |

Explication : Si le test est lancé par RC et utilise le moteur EP DMA par défaut, le test d'écriture est en fait EP DMA lu, et le test de lecture est en fait EP DMA écrit. Plus la granularité des tests est petite, plus le calendrier est important, pire les performances sont bonnes, mais la performance globale peut être améliorée en ouvrant plusieurs fils. Par rapport à EP Linux OS, RT-Thread OS est un système en temps réel, permettant aux programmes de niveau utilisateur de rapidement

répondre aux interruptions, si petit transfert de données granularité maintient un débit élevé.

### 8.6 Démo test d'espace utilisateur de performance - PCIe Loopback Test {#86-performance-user-space-test-demo---pcie-loopback-test}

#### 8.6.1 Objectif d ' essai {#861-test-objective}

Compter les scénarios typiques d'envoi et de réception des paquets, et mesurer la durée du temps de réponse du processus série.

![Figure technique originale, page 38](/docs/rockchip-pcie-ep-standard-card/assets/en-p038-vector-06.webp)

* Figure technique originale, page 38*

#### 8.6.2 Méthode d'essai {#862-testing-method}

Pour des informations détaillées, veuillez consulter le document figurant à l'adresse exemples/pcie_speed_test/README.md.

#### 8.6.3 Résultats des essais RK3588 Gen2x1 {#863-rk3588-gen2x1-test-results}

Équipement d'essai RC: RK3588-EVB1-LP4X-V10 PCIe 3.0 4 voies avec noyau principal à 2,4G et noyau secondaire à 1,8G

EP: RK3588-EVB4-LP4X-V10 PCIe 3.0 4 voies (réduites à la voie Gen2 1) avec noyau principal à 2,4G et noyau secondaire à 1,8G Version EP standard Rockchip_PCIE_EP_Standard_Card_20231215.tar.gz Paramètres d'essai: Utilisation du moteur EP DMA task_num = 1 Résultats d'essai

| Taille de la DMA | 4K |
| --- | --- |
| min/max | 105us/724us |

Explication : Si le test est lancé par RC et que le moteur EP DMA par défaut est utilisé, le test d'écriture est effectivement une lecture EP DMA et le test de lecture est effectivement une écriture EP DMA. Les résultats des tests sont des valeurs statistiques après 1 seconde de test, excluant les effets de biais du processus d'initialisation. Les résultats des tests représentent le meilleur scénario dans la transmission continue de paquets; ajuster les intervalles et autres charges au besoin pour construire un scénario le plus défavorable.

#### 8.6.4 Résultats des essais RK1820 Gen2x1 {#864-rk1820-gen2x1-test-results}

Équipement d'essai RC: RK3588-EVB1-LP4X-V10 PCIe 3.0 4 voies avec noyau principal à 2,4G et noyau secondaire à 1,8G EP: RK1820 PCIe 2.0 1 voie Version EP standard RC - Rockchip_PCIE_EP_Standard_Card_20250523_V3.1.0.tar.gz EP - RK RT-Thread SDK develop-v5.1.x branche Paramètres d'essai: Utilisation du moteur EP DMA task_num = 1 RK1820 DRAM Résultats d'essais de mémoire

| Taille de la DMA | 4K |
| --- | --- |
| min/max | 83us/139us |

Remarques :

Si le test est initié par RC et utilise le moteur EP DMA par défaut, le test d'écriture correspond en fait à la lecture EP DMA, et le test de lecture correspond à l'écriture EP DMA. Les résultats du test sont des valeurs statistiques après 1 seconde de test, excluant l'influence biaisée du processus d'initialisation. Les résultats du test représentent le meilleur scénario dans la transmission continue du paquet; veuillez ajuster les écarts et autres charges selon les exigences pour construire le pire scénario.

### 8.7 Recensement de la compatibilité {#87-compatibility-enumeration}

Objectif d'essai Valider la compatibilité et la robustesse de la détection, de l'identification et du dénombrement des panneaux EP sur différents RC. Méthode d'essai RK EP est principalement une interface avec les RC:

| Dispositif EP | Appareil RC | Botte froide | Réveillez-vous de Suspend | Chaud de bottes | Méthode de confirmation |
| --- | --- | --- | --- | --- | --- |
| RK3588 EVB4 V11 | RK3588 EVB1 V10 | 20/20 | 20/20 | 20/20 | Linux: lspci \ , grep 356a |
| RK3588 EVB4 V11 | PC ubuntu | 20/20 | 20/20 | 20/20 | Linux: lspci \ , grep 356a |
| RK3588 EVB4 V11 | Fenêtres PC | 20/20 | 20/20 | 20/20 | Gestionnaire de périphériques pour confirmer les périphériques correspondants |
| Appareil d'essai RK3568 | RK3588 EVB1 V10 | 20/20 | 20/20 | 20/20 | Linux: lspci \ , grep 356a |
| Appareil d'essai RK3568 | PC ubuntu | 20/20 | 20/20 | 20/20 | Linux: lspci \ , grep 356a |

Notes: Les produits réels devraient couvrir le plus grand nombre possible de périphériques RC cibles. Cold Boot: PC active, active, appuie sur le bouton POWER. Réveillez à partir de Suspend: RK RC: Entrez et sortez suspendez avec le bouton POWER. Ubuntu: Desktop versions peuvent entrer par les boutons d'interface, d'autres scénarios à confirmer. Windows: CTRL+L combinaison de touches à entrer, d'autres scénarios à confirmer. Hot Boot: RK3588: Entrez les privilèges root, entrez la commande reboot dans l'interface shell.

Ubuntu: Saisissez les privilèges root, entrez la commande de redémarrage dans l'interface shell. Windows: Sous le bureau, la combinaison de touches ALT+F4 pour afficher les options de réinitialisation, sélectionnez réinitialiser, certains PC supportent la réinitialisation du bouton d'alimentation directe.

### 8.8 Compatibilité EP Reset et détection de réénumération RC {#88-compatibility-ep-reset-and-rc-re-enumeration-detection}

Objectif du test Tester la robustesse de l'entreprise dans le scénario de "remise à zéro autonome" en se concentrant sur les aspects suivants : Fonctionnalité PCIe supprimer/réscan Si la communication est rétablie normalement Si l'entreprise est prospère Méthode du test Les tests suivants doivent être effectués à condition que les tests fonctionnels susmentionnés soient tous normaux, et compiler le fichier exécutable d'exemples/pcie_auto_test, se référer aux exemples/pcie_auto_test/README.md document pour déployer le test environnement. Fonctions PCIe supprimer/réscan Exécuter ./pcie_auto_test_rc 2 0 et ./pcie_auto_test_rc 3 0 côté RC pour sélectionner le 0ème périphérique pour les opérations Supprimer et Rescan. Indique si la communication est rétablie normalement Si l'entreprise est prospère Exécuter ./pcie_auto_test_rc 0 0 côté RC pour sélectionner le 0ème périphérique pour les opérations de stabilité API.

### 8.9 OTA fonctionnelle {#89-functional-ota}

Veuillez consulter la section « Carte unique EP Universal RC » pour confirmer s'il s'agit d'un formulaire de produit qui nécessite un démarrage rapide, et confirmer la solution de stockage utilisée et effectuer la vérification correspondante en OTA, notamment : Boot de stockage double EP pour une seule mémoire Pour une référence détaillée, veuillez consulter la section « Carte unique EP OTA ».

## 9. Connexion des puces de manipulation des exceptions {#9-chips-connect-exception-handling}

### 9.1 Initialisation des rapports PCIe côté RC x86 mmap Échec, fonctionnement non autorisé {#91-rc-side-x86-platform-initialization-of-pcie-reports-mmap-failed-operation-not-permitted}

```text
root@rk:/home/rc-sample# ./pcie_test 10240
resource path = /sys/bus/pci/devices/0000:01:00.0/enable
resource path = /sys/bus/pci/devices/0000:01:00.0/resource0
mmap failed, ret = 0, Operation not permitted
ep dev num : 1
Segmentation fault (core dumped)
```

Réponse : Ce problème se pose parce qu'Ubuntu, à partir de la version 20.04, a introduit une fonctionnalité de verrouillage du noyau Linux. Si Secure Boot est activé dans le BIOS, il active le verrouillage du noyau, ce qui entraîne une défaillance de mmap. Pour résoudre cela, il faut entrer le BIOS et désactiver Secure Boot pour procéder normalement.

### 9.2 Configuration d'une page énorme {#92-hugepage-configuration}

La plateforme RK prend en charge les tailles d'Hugepage de 2M, 32M et 1GB, tandis que d'autres plates-formes prennent en charge les tailles basées sur le système réel. La configuration d'une seule taille de page d'Huge doit être plus grande que la taille d'un seul tampon d'envoi et d'un seul tampon de réception dans le SDK, et le nombre de pages d'Huge doit dépasser la quantité de Buff requise. Par exemple : 5 envoient des Buffs, chaque Buff étant de 4M, et 5 reçoivent des Buffs, chaque Buff étant de 8M. Dans ce cas, il n'est pas possible de configurer Hugepage en 2M; la configuration minimale requise est de 32M. Le nombre de pages d'Huge pour envoyer des Buffs = (int) (5 / (32M / 4M)) + 1 = 1 Le nombre de pages d'Huges nécessaires pour recevoir des Buffs = (int) (5 / (32M / 8M)) + 1 = 2 La configuration finale serait default_hugepagesz=32M, hugepagesz=32M, hugepages=3

#### 9.2.1 Plateforme X86 {#921-x86-platform}

Vérifiez la taille de PagesHugesize

```text
rk@debian:~$ cat /proc/meminfo | grep Huge
HugePages_Total:       2
HugePages_Free:        2
HugePages_Rsvd:        0
HugePages_Surp:        0
Hugepagesize:    2048 kB
Hugetlb:         4096 kB
```

Modifier la taille en 1GB

Modifier le paramètre cmdline, modifier /etc/default/grub, ajouter default_hugepagesz=1G

```text
GRUB_CMDLINE_LINUX_DEFAULT="quiet default_hugepagesz=1G hugepagesz=1G hugepages=1"
GRUB_CMDLINE_LINUX=""
```

Générer la configuration

```text
/usr/sbin/grub-mkconfig -o /boot/grub/grub.cfg
```

Redémarrer le redémarrage de l'appareil ou la coupure systemctl Vérifiez la taille et le nombre, cat /proc/meminfo \ .

```text
rk@debian:~$ cat /proc/meminfo | grep Huge
HugePages_Total:       1
HugePages_Free:        1
HugePages_Rsvd:        0
HugePages_Surp:        0
Hugepagesize:    1048576 kB
Hugetlb:         1048576 kB
```

#### 9.2.2 Plateforme RK {#922-rk-platform}

Configuration de la page d'Huge

```text
+++ b/arch/arm64/configs/rockchip_linux_defconfig
@@ -1,5 +1,10 @@
 CONFIG_DEFAULT_HOSTNAME="localhost"
 CONFIG_SYSVIPC=y
+CONFIG_HUGETLBFS=y
 CONFIG_NO_HZ=y
 CONFIG_HIGH_RES_TIMERS=y
 CONFIG_PREEMPT_VOLUNTARY=y
```

Configuration de la taille et du nombre par défaut des pages d'Huge: Ajouter trois propriétés default_hugepagesz=32M hugepagesz=32M homepages=16 à la ligne cmd, configurer les pages d'Hugepages pour être 32M en taille et le nombre disponible pour être 16.

```text
+++ b/arch/arm64/boot/dts/rockchip/rk3588-linux.dtsi
@@ -6,7 +6,7 @@

 / {
        chosen: chosen {
-               bootargs = "earlycon=uart8250,mmio32,0xfeb50000 console=ttyFIQ0 irqchip.gicv3_pseudo_nmi=0 clk_gate.always_on=1 pm_domains.always_on=1 root=PARTUUID=614e0000-0000 rw rootwait";
+               bootargs = "earlycon=uart8250,mmio32,0xfeb50000 console=ttyFIQ0 irqchip.gicv3_pseudo_nmi=0 clk_gate.always_on=1 pm_domains.always_on=1 root=PARTUUID=614e0000-0000 rw rootwait default_hugepagesz=32M hugepagesz=32M hugepages=16";
        };

        cspmu: cspmu@fd10c000 {
```

Recompilez le noyau et clignez-le. Après avoir démarré, vérifiez /proc/meminfo pour confirmer si le noyau a été ajouté avec succès.

```text
[root@RK3588:/userdata]# cat /proc/meminfo | grep Huge
HugePages_Total:      16
HugePages_Free:       16
HugePages_Rsvd:        0
HugePages_Surp:        0
Hugepagesize:      32768 kB
Hugetlb:         1048576 kB
```

### 9.3 En rencontre avec des erreurs de noyau ou des erreurs de bus après avoir fonctionné sur l'utilisateur cmd Zone ou ep info Zone via les interfaces API {#93-encountering-kernel-errors-or-bus-errors-after-operating-on-the-user-cmd-area-or-ep-info-area-via-api-interfaces}

Deux raisons principales pourraient mener à cette situation :

1. Utiliser des interfaces telles que memset ou memcpy pour manipuler ce bloc de mémoire.

2. Le niveau d'optimisation de compilation de l'application dépasse -O1. Dans le premier scénario, revoyez le code pour supprimer les interfaces comme memset ou memcpy et utilisez plutôt une boucle pour la manipulation.

Dans le second scénario, vous pouvez réduire le niveau d'optimisation ou ajouter le paramètre de compilation -fno-tree-loop-optimize pour désactiver l'optimisation de boucle.

### 9.4 Construire l'environnement de compilation du pilote Windows {#94-building-the-windows-driver-compilation-environment}

Plateforme actuelle de développement et de vérification des pilotes: Version système Windows 10 2004, WDK Version 10.0.19041.685.

1. Confirmer la version du système

Cliquez-droit sur les propriétés de l'ordinateur pour vérifier la version du système ou appuyez sur Win+R et entrez le winver pour voir, en se concentrant principalement sur la version interne du système d'exploitation: 19042.1052.

```text
版本                Windows 10 专业版
版本号              20H2
安装⽇期            2021/6/5
操作系统内部版本     19042.1052
```

2. Téléchargez et installez VS2019 et WDK, consultez les tutoriels en ligne pour obtenir des conseils.

3. Désactivez l'application de signature du pilote sur l'hôte Windows, voici trois méthodes fournies : Options de démarrage avancées : Redémarrez l'ordinateur et entrez les options de démarrage avancées pendant le processus de démarrage (généralement nécessite une pression sur F8 au démarrage). Dans le menu Options de démarrage avancées, si vous voyez "Disable signature du pilote enforcement" ou une option similaire, et cette option est sélectionnée, alors la vérification de signature numérique est désactivée. Utilisation de Command Prompt (seulement pour une désactivation temporaire) : Open Command Prompt (en tant qu'administrateur). Saisissez la commande suivante : bcdedit /set testsigning on Using Local Group Policy Editor (applicable pour Windows Pro et versions supérieures) : Ouvrez "Local Group Policy Editor" (gpedit.msc). Naviguez vers « Configuration informatique » -> « Modèles administratifs » -> « Système » -> « Installation du pilote ». Examiner le réglage pour "Dispositif: Autoriser l'installation de pilotes non signés". Si ce paramètre est activé, cela signifie que la vérification de la signature numérique peut être désactivée. Redémarrer l'ordinateur, si vous voyez les mots "Mode de test" dans le coin inférieur droit du bureau, cela indique que la vérification de signature numérique est désactivée. Si les signatures numériques ne sont pas désactivées, le pilote ne pourra pas installer.

4. Charger le projet Compilation Le fichier de projet VS est situé dans le répertoire build/windows/rk_projects, il suffit d'ouvrir le rk_projects.sln. Le projet rc_pcie est le projet pilote, prenant en charge 4 configurations (différentes configurations sont dues à certaines API qui sont dépréciées après Windows 10 2004 et nécessitent une isolation par configurations) : Debug_eq_win10_2004 : Environnement de débogage, pour les systèmes supérieurs à Windows 10 2004 Debug_less_win10_2004 : Environnement de débogage, pour les systèmes inférieurs ou égaux à Windows 10 2004 Release_eq_win10_2004 : Environnement de sortie, pour les systèmes supérieurs à Windows 10 2004 Release_less_win10_2004 : Environnement de sortie, pour les systèmes inférieurs ou égaux à Windows 10 2004 Les exemples de projet sont le projet de test, supportant les configurations de débogage et de libération, utilisé pour vérifier si le pilote fonctionne correctement. Après une compilation réussie, les fichiers de pilote et de test seront affichés dans le répertoire build/windows/rk_projects/x64.

### 9.5 Erreur d'exécution d'application Windows: MSVCP140.dll et vcruntime140.dll Non trouvé {#95-windows-application-execution-error-msvcp140dll-and-vcruntime140dll-not-found}

Télécharger et installer Visual C++ Redistributable pour Visual Studio 2015

### 9.6 Erreur survenant lorsque vous essayez de modifier les paramètres du programme de débogage dans le mode de débogage Windows. La valeur est protégée par la politique Secure Boot et ne peut être modifiée ou supprimée {#96-error-occurs-when-attempting-to-modify-debug-program-settings-in-windows-debugging-mode-the-value-is-protected-by-secure-boot-policy-and-cannot-be-modified-or-deleted}

Entrez le BIOS de Windows 10 et désactivez Secure Boot en définissant "Secure Boot" à "Disable".

## 10. Référence API de connexion de puces {#10-chips-connect-api-reference}

Pour une référence détaillée, veuillez consulter le document Rockchip_Developer_Guide_PCIE_EP_Standard_Card_APIs.

{% endraw %}
