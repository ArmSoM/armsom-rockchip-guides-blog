---
title: Guide de contrôle de la qualité et de la conformité du signal USB Rockchip
description: Guide de contrôle de la qualité et de la conformité du signal USB Rockchip — V2,7.0
excerpt: Guide de contrôle de la qualité et de la conformité du signal USB Rockchip
translation_key: 164-rockchip-usb-sq-test
slug: 164-rockchip-usb-sq-test
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- USB
- PHY
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide de contrôle de la qualité et de la conformité du signal USB Rockchip

Référence de la plateforme: Chinese source V2.7.0 (RK-CS-YF-094) liste 29/30/31/32/33/35, PX, RV, Sofia et MCU séries et toutes les versions du noyau; cela ne promet pas de support sur chaque ArmSoM. Vérifiez le SoC exact, contrôleur, port, BSP, noyau et TRM, en particulier la puissance/les rapports Type-C. Ce sont des exemples sources, pas des mesures matérielles ArmSoM. Seul un PDF chinois est disponible; les quatre langues conservent les images originales.

Attention : io écrit directement des registres ; le mode/power switching est risqué et aucune commande matérielle n'a été exécutée. Les ambiguïtés de source retenues : certains chemins de chat/... manquent d'une barre oblique; les sections hôtes disent Device; BER est écrit 10e-12; le texte du canal de périphérique dit 11 pouces tandis que la capture d'écran dit 5 pouces; la limite de 10 cm est non spécifié. Le tableau 6 apparaît sous l'étiquette de l'appareil, mais les colonnes Host. Les adresses et constantes originales n'ont pas été devinées ou modifiées.

Préface technique : USB2 couvre Haute/Full/Low Speed, détaillant la qualité des signaux haute vitesse et la sensibilité du récepteur. USB3 détails Tx Conformité; Rx fournit des principes et des précautions uniquement. Les contrôleurs Rockchip sont indépendants : consultez le TRM avant de sélectionner les commandes. Les instruments comprennent Agilent, Tektronix et LeCroy; suivez le manuel du fabricant pertinent. Toutes les commandes de test USB se réfèrent au port en cours de test.

Les autres éléments USB2 comprennent les paramètres de paquets, le calendrier CHIRP, le calendrier de suspension/reprise/reset, le J/K d'essai et SE0_NAK. Les commandes sont organisées par modèle de contrôleur et nécessitent une certaine connaissance du logiciel; utilisez Rockchip USB SQ Tool pour trouver les commandes directement par noms de port schématiques.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)

## 1. Essai de conformité USB 2.0 {#1-usb-20-compliance-test}

### 1.1 Éléments d'essai de conformité USB2 {#11-usb2-compliance-test-items}

Les tests de qualité des signaux USB 2.0 Tx couvrent le diagramme des yeux, la vitesse de signal, la largeur du paquet, la plage de tension transversale (faible/pleine vitesse), les jitters JK/KJ, les jitters consécutifs, la monotonicité (haute vitesse) et les temps de montée/d'automne. La sensibilité du récepteur Rx USB 2.0 couvre la sensibilité, le seuil de squuelch et le champ SYNC minimum.

### 1.2 Commandes et outils USB2 Tx {#12-usb2-tx-commands-and-tools}

USB 2.0 Tx SQ définit le contrôleur Test Control registre pour entrer en mode Packet test. Le contrôleur envoie en permanence un schéma de test périodique; l'oscilloscope analyse sa forme d'onde pour assurer l'intégrité du signal. Les ports de périphérique Rockchip entrent dans ce mode en utilisant des commandes ou un outil de test; les ports hôtes nécessitent des commandes.

#### 1.2.1 Commandes et outils de périphérique USB2 Tx {#121-usb2-device-tx-commands-and-tools}

Les commandes USB 2.0 Device SQ sont listées dans le tableau 1 et peuvent être saisies sur UART ou ADB. Tableau 1: Commandes USB 2.0 de la SQ périphérique.

| Puce | Appareil DWC2_0 OTG 2.0 | Appareil DWC3_0 OTG 2.0 | Appareil DWC3_1 OTG 2.0 |
| --- | --- | --- | --- |
| RK1808 | N.A | io -4 0xfd00c704 0x8c000a08 | N.A |
| RK1820 | N.A | io -4 0x102500c704 0x8c000a08 | io -4 0x102400c704 0x8c000a08 |
| RK2108 | io -4 0x41300804 0x40 | N.A | N.A |
| RK2116 | io -4 0x40040804 0x40 | N.A | N.A |
| RK2118 | io -4 0x50040804 0x40 | N.A | N.A |
| RK2206 | io -4 0x43040804 0x40 | N.A | N.A |
| RK29XX RK30XX RK31XX | io -4 0x10180804 0x40 | N.A | N.A |
| RK3228 RK3229 | io -4 0x30040804 0x40 | N.A | N.A |
| RK3288 RK3228H RK3328 RK3368 | io -4 0xff580804 0x40 | N.A | N.A |
| RK3308 RK3308B-S RK3308H-S | io -4 0xff400804 0x40 | N.A | N.A |
| RK3326 RK3326S PX30 PX30S | io -4 0xff300804 0x40 | N.A | N.A |
| RV1103 RV1106 | N.A | io -4 0xffb0c704 0x8c000a08 | N.A |
| RV1103B | N.A | io -4 0x20b0c704 0x8c000a08 | N.A |
| RV1108 | io -4 0x30180804 0x40 | N.A | N.A |
| RV1126 RV1109 | N.A | io -4 0xffd0c704 0x8c000a08 | N.A |
| RV1126B | N.A | io -4 0x2150c704 0x8c000a08 | N.A |
| SOFIA-3GR | io -4 0xe2100804 0x40 | N.A | N.A |
| RK3366 | io -4 0xff4c0804 0x40 | io -4 0xff50c704 0x8c000a08 | N.A |
| RK3399 | N.A | io -4 0xf80c704 0x8c000a08 | io -4 0xf90c704 0x8c000a08 |
| RK3506 | io -4 0xff740804 0x40 | N.A | N.A |
| RK3528 | N.A | io -4 0xfe50c704 0x8c000a08 | N.A |
| RK3538 | N.A | io -4 0xfc00c704 0x8c000a08 | N.A |
| RK3562 | N.A | io -4 0xfe50c704 0x8c000a08 | N.A |
| RK3576 | N.A | io -4 0x2300c704 0x8c000a08 | io -4 0x2340c704 0x8c000a08 |
| RK3566 RK3568 | N.A | io -4 0xfcc0c704 0x8c000a08 | N.A |
| RK625 | io -4 0x40180804 0x40 | N.A | N.A |
| RK3588 RK3588S | N.A | io -4 0xfc00c704 0x8c000a08 | io -4 0xfc40c704 0x8c000a08 |

RK3506 OTG1 Commande de périphérique: `io -4 0xff780804 0x40`. Sinon, utilisez l'outil USB-IF USB HSET : USBHSET pour EHCI ou USBHSET pour XHCI. Téléchargements :

- EHCI 32 bits: https://www.usb.org/document-library/usbhset-ehci-32-bit
- EHCI 64 bits: https://www.usb.org/document-library/usbhset-ehci-64-bit
- xHCI 32 bits: https://www.usb.org/document-library/xhsett-x32
- xHCI 64 bits: https://www.usb.org/document-library/xhsett-x64e (URL source)

Procédure de base:

1. Connectez le port de périphérique en test au PC avec un câble USB.

2. Ouvrez l'outil, sélectionnez Appareil, puis cliquez sur ESSAI (Figure 1).

![Chiffre source — PDF p9](/docs/rockchip-usb-sq-test/assets/cn-p009-figure-01.webp)

Graphique 1. Sélectionnez le type d'essai.

3. Sélectionnez le dispositif cible et le PACKET D'ESSAI, puis EXECUTE (figure 2). Le contrôleur entre en mode Packet Test et envoie des paquets périodiques avec la forme d'onde indiquée à la figure 3.

![Chiffre source — PDF p9](/docs/rockchip-usb-sq-test/assets/cn-p009-figure-02.webp)

Graphique 2. Sélectionnez l'appareil et la commande de test.

![Chiffre source — PDF p10](/docs/rockchip-usb-sq-test/assets/cn-p010-figure-01.webp)

Graphique 3. Forme d'onde d'essai.

#### 1.2.2 Commandes USB2 Host Tx {#122-usb2-host-tx-commands}

USB 2.0 Host SQ nécessite des commandes; aucun outil de test dédié n'est fourni. Saisissez les commandes des tableaux 2 à 4 sur ADB ou UART. Tableau 2: Commandes USB 2.0 Host SQ (a).

| Puce | DWC2_0 OTG Host 2.0 | Hôte DWC2_1 2.0 | Hôte EHCI_0 2.0 |
| --- | --- | --- | --- |
| RK1808 | N.A | N.A | io -4 0xffd80054 0x40000 |
| RK2116 | io -4 0x4040440 0x8000 | N.A | N.A |
| RK2118 | io -4 0x50040440 0x8000 | N.A | N.A |
| RK2206 | io -4 0x43040440 0x8000 | N.A | N.A |
| RK29XX RK30XX RK3188 | io -4 0x10180440 0x8000 | io -4 0x101c0440 0x8000 | N.A |
| RK312X | io -4 0x10180440 0x8000 | io -4 0x101c0440 0x8000 | io -4 0x101c0054 0x40000 |
| RK3228 RK3229 | io -4 0x30040440 0x8000 | N.A | io -4 0x30080054 0x40000 |
| RK3288 | io -4 0xff580440 0x8000 | io -4 0xff540440 0x8000 | io -4 0xff500054 0x40000 |
| RK3308 RK3308B-S RK3308H-S | io -4 0xff40040 0x8000 | N.A | io -4 0xff440054 0x40000 |
| RK3326 RK3326S | io -4 0xff300440 0x8000 | N.A | N.A |
| PX30 PX30S | io -4 0xff300440 0x8000 | N.A | io -4 0xff340054 0x40000 |
| RK3228H RK3328 | io -4 0xff580440 0x8000 | N.A | io -4 0xff5c0054 0x40000 |
| RK3366 | io -4 0xff4c0440 0x8000 | N.A | io -4 0xff480054 0x40000 |
| RK3368 | io -4 0xff580440 0x8000 | N.A | io -4 0xff500054 0x40000 |
| RV1108 | io -4 0x30180440 0x8000 | N.A | io -4 0x30140054 0x40000 |
| RV1126 RV1109 | N.A | N.A | io -4 0xffe00054 0x40000 |
| RV1126B | N.A | N.A | io -4 0x21480054 0x40000 |
| SOFIA-3GR | io -4 0xe2100440 0x8000 | N.A | N.A |
| RK3399 | N.A | N.A | io -4 0xfe380054 0x40000 |
| RK3506 | io -4 0xff740440 0x8000 | io -4 0xff780440 0x8000 | N.A |
| RK3528 | N.A | N.A | io -4 0xff100054 0x40000 |
| RK3538 | N.A | N.A | io -4 0xfc100054 0x40000 |
| RK3562 | N.A | N.A | io -4 0xfed00054 0x40000 |
| RK3566 RK3568 | N.A | N.A | io -4 0xfd800054 0x40000 |
| RK3588 RK3588S | N.A | N.A | io -4 0xfc800054 0x40000 |

Tableau 3. Commandes USB 2.0 Host SQ (b).

| Puce | Hôte EHCI_1 2.0 | Hôte EHCI_2 2.0 | Hôte EHCI_HSIC 2.0 |
| --- | --- | --- | --- |
| RK3168 RK3188 | N.A | N.A | io -4 0x10240054 0x40000 |
| RK3288 | N.A | N.A | io -4 0xff5c0054 0x40000 |
| RK3228 RK3229 | io -4 0x300c0054 0x40000 | io -4 0x30100054 0x40000 | N.A |
| RK3368 | N.A | N.A | io -4 0xff5c0054 0x40000 |
| RK3399 | io -4 0xfe3c0054 0x40000 | N.A | io -4 0xfe340054 0x40000 |
| RK3566 RK3568 | io -4 0xfd880054 0x40000 | N.A | N.A |
| RK3588 RK3588S | io -4 0xfc880054 0x40000 | N.A | N.A |

Tableau 4. Commandes USB 2.0 Host SQ (c).

| Puce | DWC3_0 OTG Host 2.0 | DWC3_1 OTG Host 2.0 |
| --- | --- | --- |
| RK1808 | io -4 0xfd000424 0x40000000 | N.A |
| RK1820 | io -4 0x1025000424 0x40000000 | io -4 0x1024000424 0x40000000 |
| RK3228H | io -4 0xff600424 0x40000000 | N.A |
| RK3366 | io -4 0xff500424 0x40000000 | N.A |
| RK3399 | io -4 0xfe800424 0x40000000 | io -4 0xfe900424 0x40000000 |
| RV1103 RV1106 | io -4 0xffb00424 0x40000000 | N.A |
| RV1103B | io -4 0x20b00424 0x40000000 | N.A |
| RV1126 RV1109 | io -4 0xffd00424 0x40000000 | N.A |
| RV1126B | io -4 0x215000424 0x40000000 | N.A |
| RK3528 | io -4 0xfe500424 0x40000000 | N.A |
| RK3538 | io -4 0xfc000424 0x40000000 | N.A |
| RK3562 | io -4 0xfe500424 0x40000000 | N.A |
| RK3566 RK3568 | io -4 0xfcc00424 0x40000000 | io -4 0xfd000424 0x40000000 |
| RK3576 | io -4 0x23000424 0x40000000 | io -4 0x23400424 0x40000000 |
| RK3588 RK3588S | io -4 0xfc000424 0x40000000 | io -4 0xfc400424 0x40000000 |

### 1.3 Configuration de USB2 Tx {#13-usb2-tx-setup}

Utilisez un oscilloscope avec un logiciel de test USB, comme Agilent 9000/90000, Tektronix ou LeCroy. Cet exemple utilise Agilent 9000: MSO9254A avec le logiciel N5416A USB2; 113xA sonde différentielle active; E2678A tête de sonde différentielle; E2649-66401 Appareil et E2649-66402 Accessoires d'hôte; câble USB2. Le câble doit satisfaire strictement aux spécifications USB2. Utiliser des masques de fin proche pour les câbles de longueur inférieure à 10 cm, Far End de longueur supérieure à 10 cm. Une longueur excessive du câble ou une inadéquation de l'impédance peut causer des défaillances de la quasi-fin.

### 1.4 Procédure Tx USB2 {#14-usb2-tx-procedure}

1. Construisez l'installation. Pour Agilent, suivez l'option de test de conformité N5416A USB 2.0 et le test SQ de périphérique haute vitesse USB2.0 Agilent. Pour Tektronix/LeCroy, obtenir des instructions sur leurs sites officiels. La figure 4 montre une configuration de SQ de périphérique Agilent USB2.

![Chiffre source — PDF p14](/docs/rockchip-usb-sq-test/assets/cn-p014-figure-01.webp)

Graphique 4. Configuration de la SQ de USB2 agile.

2. Entrez le mode Packet d'essai. Première confirmation de communication USB normale. Pour un port de périphérique OTG, connectez-le au PC par le biais du fixture/cable et vérifiez la reconnaissance du PC, puis utilisez les commandes de périphérique ou l'outil PC décrit plus tôt. Pour les ports hôtes, la procédure diffère entre les installations et les oscilloscopes; des exemples d'Agilent et de Tektronix suivent.

2.1 Équipement d ' essai agile

Connectez l'hôte en test à une extrémité du montage et un dispositif haute vitesse comme un lecteur flash à l'autre (figure 5), puis exécutez la commande test.

![Chiffre source — PDF p15](/docs/rockchip-usb-sq-test/assets/cn-p015-figure-01.webp)

Graphique 5. Connexions de fixations USB2 Agilent.

2.2 Équipement Tektronix : son montage n'a qu'un seul port pour l'hôte, donc il ne peut pas connecter simultanément un autre dispositif High-Speed. Déconnectez le montage, attachez un périphérique haute vitesse comme un lecteur flash à l'hôte, et exécutez la commande test. Une fois le mode test entré, retirez l'appareil, connectez le montage et l'essai. Un dispositif haute vitesse est obligatoire; n'utilisez pas de souris ou de clavier Full-/Low-Speed.

3. Analysez la forme d'onde avec un logiciel USB automatisé. En mode test, des modèles périodiques continus de paquets d'essai sont visibles sur l'oscilloscope (figure 6). Son logiciel les analyse et génère le rapport de test complet.

![Chiffre source — PDF p16](/docs/rockchip-usb-sq-test/assets/cn-p016-figure-01.webp)

Graphique 6. Analyse de la qualité du signal USB2.

### 1.5 Analyse du diagramme oculaire USB2 {#15-usb2-eye-diagram-analysis}

#### 1.5.1 Diagramme des yeux standard USB2 {#151-standard-usb2-eye-diagram}

USB2 utilise des masques oculaires de proximité et de fin lointaine. Pour les LS haute vitesse, les câbles de moins de 10 cm entre le port et le montage utilisent le point de départ; de plus de 10 cm utilisent le point de départ. Pour une qualité fiable de Rockchip USB2, la source recommande le masque Near End plus strict comme référence commune. Les figures 7/8 montrent des yeux standard avec chaque masque.

![Chiffre source — PDF p16](/docs/rockchip-usb-sq-test/assets/cn-p016-figure-02.webp)

Graphique 7. Schéma de l'œil de USB2 à vitesse élevée près de la fin.

![Chiffre source — PDF p17](/docs/rockchip-usb-sq-test/assets/cn-p017-figure-01.webp)

Graphique 8. USB2 Diagramme de l'œil de la pointe de la vitesse élevée. Un œil standard a de fines traces claires et une large ouverture. L'interférence intersymbole déforme les formes d'onde, empêche les symboles de s'aligner et brouille/ferme l'œil. Le bruit ajouté brouille les traces et rétrécit l'ouverture. L'ouverture des yeux indique donc une distorsion et une sévérité de l'interférence intersymbole.

#### 1.5.2 Problèmes de diagrammes oculaires USB2 {#152-usb2-eye-diagram-problems}

1. Aucun déclencheur de test oculaire détecté : vérifiez les réglages du câblage de fixation et de l'oscilloscope USB-software. Recherchez le modèle périodique de la figure 1-3. Son absence peut signifier que la commande de test a échoué ou est incorrecte.

2. Une distorsion grave, telle qu'une erreur d'amplitude ou un effondrement, indique généralement une procédure d'essai incorrecte. Dans la figure 9, l'amplitude est deux fois normale; avec Agilent, cela signifie généralement que les terminaisons de SMA de 50 ohms sont manquantes sur D+/D-. L'effondrement de la figure 10 signifie généralement que l'interrupteur de montage Agilent n'est pas allumé.

![Chiffre source — PDF p18](/docs/rockchip-usb-sq-test/assets/cn-p018-figure-01.webp)

Graphique 9. Distorsion de l'amplitude des yeux.

![Chiffre source — PDF p18](/docs/rockchip-usb-sq-test/assets/cn-p018-figure-02.webp)

Graphique 10. Le signal oculaire s'effondre.

3. Oeil fermé : La figure 11 croise le masque. Vérifier le DP/DM pour les dispositifs ESD ou les commutateurs électroniques à haute capacité; les retirer pour les retester s'il y a lieu. Régler la force de l'entraînement PHY et les bords de montée/d'arrivée dans le logiciel avec support d'ingénierie USB-driver.

![Chiffre source — PDF p18](/docs/rockchip-usb-sq-test/assets/cn-p018-figure-03.webp)

Graphique 11. Oeil USB fermé.

4. Un œil flou ou à rayures denses (figure 12) indique un crosstalk sévère, peut-être un mauvais ajustement de l'impédance ou un bruit. Premier contrôle/suppression des pièces ESD à haute capacité ou des commutateurs sur DP/DM et retest. Vérifiez ensuite l'impédance du câble ou remplacez le câble. Enfin, inspecter le routage des PCB, la source d'horloge USB 24 MHz et l'ondulation de l'alimentation PHY.

![Chiffre source — PDF p19](/docs/rockchip-usb-sq-test/assets/cn-p019-figure-01.webp)

Graphique 12. Un œil USB flou.

### 1.6 Essai de conformité Rx de USB2 Rx {#16-usb2-rx-compliance-test}

#### 1.6.1 Principe de sensibilité du récepteur USB2 {#161-usb2-receiver-sensitivity-principle}

Spécifications de test de conformité électrique USB 2.0 1.07 définit la sensibilité du récepteur EL_16 @ Squelch, EL_17 Sensibilité du récepteur et champ SYNC minimum EL_18. Mettre le DUT en mode SE0_NAK. Un générateur simule un hôte USB envoyant des paquets IN; les paquets reçus correctement provoquent des réponses DUT NAK. Varier l'amplitude IN et observer NAK pour mesurer la sensibilité. EL_16 balaye haut à bas : la réponse inférieure à 100 mV signifie une sensibilité et une défaillance excessives. EL_17 balaye bas à haut : aucune réponse stable au-dessus de 200 mV ne signifie une sensibilité et une défaillance inadéquates. La limite originale de EL_17 était de 150 mV, modifiée par ECN pour atteindre 200 mV. Puisque le générateur agit comme hôte, seuls les ports en amont de périphérique/HUB peuvent être testés, pas Host. Modèle NAK : synchronisation 32 bits (31 zéros + un 1), puis 8 bits NAK PID 10100101.

#### 1.6.2 Commandes USB2 Rx {#162-usb2-rx-commands}

Tableau 5. Commandes USB2 Test SE0_NAK.

| Puce | Commande USB 2.0 Test SE0_NAK |
| --- | --- |
| RK1808 | io -4 0xfd00c704 0x8c000a06 |
| RK1820 | io -4 0x102500c704 0x8c000a06 |
| RK2108 | io -4 0x41300804 0x30 |
| RK2116 | io -4 0x40040804 0x30 |
| RK2206 | io -4 0x43040804 0x30 |
| RK29XX RK30XX RK31XX | io -4 0x10180804 0x30 |
| RK3228 RK3229 | io -4 0x30040804 0x30 |
| RK3288 RK3228H RK3328 RK3368 | io -4 0xff580804 0x30 |
| RK3308 RK3308B-S RK3308H-S | io -4 0xff400804 0x30 |
| RK3326 RK3326S PX30 PX30S | io -4 0xff300804 0x30 |
| RV1103 RV1106 | io -4 0xffb0c704 0x8c000a06 |
| RV1108 | io -4 0x30180804 0x30 |
| RV1126 RV1109 | io -4 0xffd0c704 0x8c000a06 |
| RV1126B | io -4 0x2150c704 0x8c000a06 |
| RK3399 | io -4 0xf80c704 0x8c000a06 |
| RK3566 RK3568 | io -4 0xfcc0c704 0x8c000a06 |
| RK625 | io -4 0x40180804 0x30 |
| RK3588 RK3588S | io -4 0xfc00c704 0x8c000a06 |

#### 1.6.3 Procédure USB2 Rx {#163-usb2-rx-procedure}

Pour la procédure standard, voir la section 4.2.1 Sensibilité du récepteur de port amont dans la spécification d'essai de conformité électrique USB 2.0 1.07. Cet exemple utilise l'équipement Tektronix.

##### 1.6.3.1 Précautions à prendre en cas de USB2 Rx {#1631-usb2-rx-precautions}

Avant d'émettre des commandes, connectez DUT à travers le fixture à un PC Host afin que le PHY de périphérique ne suspende pas. Entrez le test SE0_NAK par UART. Pendant EL_18, lorsque le générateur Tektronix passe de 32 bits à 12 bits SYNC, inverser sa polarité de canal.

##### 1.6.3.2 Procédure USB2 Rx {#1632-usb2-rx-procedure}

1. Connectez DUT à travers le dispositif de sensibilité au générateur et à l'oscilloscope Tektronix comme dans la figure 13.

![Chiffre source — PDF p22](/docs/rockchip-usb-sq-test/assets/cn-p022-figure-01.webp)

Graphique 13. Connexions Rx Tektronix USB2 Rx.

![Chiffre source — PDF p23](/docs/rockchip-usb-sq-test/assets/cn-p023-figure-01.webp)

Graphique 14. Générateur de signal Tektronix.

![Chiffre source — PDF p23](/docs/rockchip-usb-sq-test/assets/cn-p023-figure-02.webp)

Graphique 15. Fixation de sensibilité pour appareil USB2 Rx.

2. Réglez le commutateur DIP ON et connectez le fixture à l'hôte PC.

3. Sélectionnez la commande Table 5 et entrez-la par UART pour mettre DUT en mode SE0_NAK.

4. Réglez le commutateur DIP de montage OFF.

5. Configurez le modèle d'essai Tektronix et exécutez EL_16, EL_17 et EL_18 en séquence.

##### 1.6.3.3 Analyse des résultats USB2 Rx {#1633-usb2-rx-result-analysis}

La figure 16 montre l'oscilloscope qui échantillonne le générateur IN et la réponse DUT NAK en temps réel et qui produit le rapport de test illustré.

![Chiffre source — PDF p24](/docs/rockchip-usb-sq-test/assets/cn-p024-figure-01.webp)

Graphique 16. Signaux USB2 Rx.

![Chiffre source — PDF p24](/docs/rockchip-usb-sq-test/assets/cn-p024-figure-02.webp)

Graphique 17. Rapport USB2 Rx. Si EL_16/EL_17 échoue, essayez de régler le paramètre USB2 PHY Squelch; voir l'outil Rockchip USB SQ.

## 2. Essai de QS de USB2 HUB {#2-usb2-hub-sq-test}

Le HUB SQ couvre les ports en amont et en aval, mais les produits typiques ne nécessitent que des essais en aval orientés vers l'utilisateur, qui sont décrits ici. HUBS USB2 communs: FE1.1, FE1.1S, GL850, GL852, USX2064, HX2VL; HSIC HUBs: USB4604, GL850H. USB2 prend en charge les deux méthodes ci-dessous; HSIC seulement la méthode 2. La méthode 1 utilise les commandes de test Host : identifiez le contrôleur Host connecté et sa commande dans les tableaux 2 à 4, puis suivez la procédure USB2 pour chaque port en aval. Tous les ports utilisent la même commande/procédure. La méthode 2 compile/exécute un script : plus complexe, mais universel pour USB2 et HSIC HUBs.

1. Télécharger et compiler USB_HUB_Compliance_Test_Script à partir de https://redmine.rockchip.com.cn/documents/113 .

2. Copiez l'exécutable linux-eye compilé dans le répertoire de données système, lancez `chmod 777 linux-eye`, puis lancez linux-eye et entrez les commandes de test comme demandé :

```text
[root@hari LinuxEye]# ./linuxEye
LinuxEye - select one of the following hub for testing.
[ 0] 4-port Full-Speed hub at tier 2 of Bus 3
(VID: 0451, PID: 1446, Address: 3)
[ 1] 4-port High-Speed hub at tier 2 of Bus 1
(VID: 1A40, PID: 0101, Address: 15)
[ 2] 4-port High-Speed hub at tier 2 of Bus 1
(VID: 1A40, PID: 0101, Address: 10)
[ 3] 7-port High-Speed hub at tier 3 of Bus 1
(VID: 1A40, PID: 0201, Address: 50)
Please enter [0 ~ 3] to select a hub or 'q' to quit: 2 （表⽰共有4个HUB， 测试HUB[2]）
[ 1] is connected to Low-Speed device
[ 2] is open
[ 3] is connected to High-Speed device
[ 4] is connected to Low-Speed device
Please enter [1 ~ 4] to select a port or 'q' to quit: 2 （表⽰测试HUB的第2个port）
LinuxEye - Start testing port 2 of device 10 on bus 1
Type 'q' to stop the test: q (退出测试脚本)
[root@hari LinuxEye]#
```

## 3. Essai de conformité USB3 {#3-usb3-compliance-test}

USB3 possède une architecture bibus, ajoutant SuperSpeed à USB2. Le bus SuperSpeed fonctionne à 5 Gbps avec un codage ANSI 8b/10b, un duplex complet et une longueur de câble jusqu'à 3 m. La figure 18 montre une architecture typique.

![Chiffre source — PDF p26](/docs/rockchip-usb-sq-test/assets/cn-p026-figure-01.webp)

Graphique 18. Architecture de bus USB3.

### 3.1 Spécifications supplémentaires d ' essai USB3 {#31-additional-usb3-test-specifications}

L'étalonnage/essai se fait à la fin du canal de conformité, représentant l'interconnexion la plus défavorable : câble hôte 3 m + trace de 5 pouces; dispositif 3 m + trace de 11 pouces. Tx permet l'intégration de canaux en utilisant des paramètres S dorés. Calculer DJ/RJ/TJ à la source spécifiée 10e-12 BER et la conformité aux tests Pj à 10, 20 et 33 MHz. Après le processus avec CTLE et analyser l'œil égalisé : les signaux 5 Gbps peuvent se fermer après une longue transmission câble/PCB ; le récepteur CTLE compense la perte de haute fréquence, donc le logiciel d'oscilloscope a besoin de CTLE pour des résultats réalistes. Calibration des yeux du récepteur de périphérique : 145 mVp-p; Hôte : 180 mVpp.

Les essais électriques USB3 comprennent des essais de conformité Tx, Rx Tolerance et des essais de câbles/connecteurs.

### 3.2 Essai de conformité Tx USB3 {#32-usb3-tx-compliance-test}

#### 3.2.1 Prescriptions relatives au Tx USB3 {#321-usb3-tx-requirements}

L'émetteur doit émettre des modèles spécifiés. Une portée en temps réel analyse l'œil, l'amplitude, les embrouillements, le taux moyen de données et le temps d'élévation/d'automne. Contrairement à USB2, 5 Gbps USB3 avec une amplitude inférieure a besoin d'une portée supérieure à 12 GHz et de bruit faible. Le point d'essai spécifié est la fin du canal de conformité, et non une mesure directe de montage. Les modèles de canal Hôte câble 3 m + PCB 5 pouces ou Device 3 m + PCB 11 pouces. USB3 fournit des modèles de paramètres S. En pratique, connectez DUT directement à travers le fixture et intégrez le canal dans la portée en utilisant des paramètres S. TP1 dans la figure 19 est le point de mesure.

![Chiffre source — PDF p27](/docs/rockchip-usb-sq-test/assets/cn-p027-figure-01.webp)

Graphique 19. Modèle d'essai USB3 Tx.

![Chiffre source — PDF p27](/docs/rockchip-usb-sq-test/assets/cn-p027-figure-02.webp)

Graphique 20. USB3 Tx exigences oculaires.

transcription modifiable de la table d'images (les textes de notes référencés ne sont pas fournis dans l'image):

| Caractéristiques du signal | Minimum | Nominal | Maximum | Unités | Numéros de note |
| --- | --- | --- | --- | --- | --- |
| Hauteur des yeux | 100 |  | 1200 | mV | 2, 4 |
| J |  |  | 0.43 | UI | 1, 2, 3 |
| Rj |  |  | 0.23 | UI | 1, 2, 3, 5 |
| Tj |  |  | 0.66 | UI | 1, 2, 3 |

![Chiffre source — PDF p28](/docs/rockchip-usb-sq-test/assets/cn-p028-figure-01.webp)

Graphique 21. USB3 Tx exigences électriques.

transcription modifiable de la table d'images (les textes de notes référencés ne sont pas fournis dans l'image):

| Symbole | Paramètre | 5,0 GT/s | Unités | Commentaires |
| --- | --- | --- | --- | --- |
| UI | Intervalle unitaire | 199.94 (min); 200.06 (max.) | ps | L'UI correspond à une tolérance de ± 300 ppm par appareil; la période exclut les variations induites par la SSC. |
| V_TX-DIFF-PP | Volets différentiels p-p Tx | 0,8 (min); 1,2 (max.) | V | Nominal 1 V p-p. |
| V_TX-DIFF-PP-LOW | Balancement de tension différentiel de faible puissance p-p Tx | 0,4 (min); 1,2 (max.) | V | Voir rubrique 6.7.2. Aucune exigence de dé-accentuation dans ce mode; spécifique à la mise en œuvre. |
| V_TX-DE-RATIO | Tx de-emphase | 3,0 (min); 4,0 (max.) | dB | Nominal 3.5 dB. |

#### 3.2.2 Éléments d ' essai USB3 Tx {#322-usb3-tx-test-items}

LFPS (End proche); SSC (End proche); Tx (End proche/End arrière): diagramme oculaire, Tj/Rj/Dj et amplitude.

![Chiffre source — PDF p28](/docs/rockchip-usb-sq-test/assets/cn-p028-figure-02.webp)

Graphique 22. Options de Tx Agilent USB3.

#### 3.2.3 Mode d ' essai USB3 Tx {#323-usb3-tx-test-mode}

USB3 nécessite le mode de conformité avant les tests d'intégrité des signaux Tx. Après la première sortie du LFPS pendant le scrutin, le contrôleur quitte le système de vote.LFPS pour le mode de conformité (figure 23).

![Chiffre source — PDF p29](/docs/rockchip-usb-sq-test/assets/cn-p029-figure-01.webp)

Graphique 23. Entrée du mode de conformité USB3.

#### 3.2.4 Configuration de USB3 Tx {#324-usb3-tx-setup}

Agilent recommande sa portée de la série 90000 (jusqu'à 13 GHz), son logiciel de conformité automatisé U7243A et son appareil de montage U7242A pour les tests d'émetteurs USB3.

![Chiffre source — PDF p29](/assets/localized/figures/en/cf59f9f56625be5d6c61.webp)

Graphique 24. Configuration de Tx Agilent USB3.

![Chiffre source — PDF p29](/docs/rockchip-usb-sq-test/assets/cn-p029-figure-03.webp)

Graphique 25. Support pour le montage de USB3 Tx U7242.

Agilent offre également N7015A pour USB3.1 Gen1 Type-C (figure 26), en utilisant le même logiciel que U7242A. Pour les essais d'intégrité des signaux de type C USB3/3.1, voir la trousse d'essai de type C Keysight N7015A-16A.

![Chiffre source — PDF p30](/docs/rockchip-usb-sq-test/assets/cn-p030-figure-01.webp)

Graphique 26. Support de type C de l'Agilent N7015A. La configuration de Tektronix est illustrée à la figure 27. USB-Tx sur DPO/MSO70000 fournit des mesures automatisées d'émetteur USB3: https://www.tek.com.cn/datasheet/usb3-transmitter-and-receiver-solutions-datasheet .

![Chiffre source — PDF p31](/docs/rockchip-usb-sq-test/assets/cn-p031-figure-01.webp)

Graphique 27. Connexions Tektronix USB3 Tx.

#### 3.2.5 Commandes USB3 Device Tx {#325-usb3-device-tx-commands}

Certaines puces nécessitent une commande Device Tx pour déclencher CP1. Saisissez-le seulement lorsque la portée demande CP1; sinon, le changement de CP0/CP1 peut être anormal. Le tableau 6 énumère ces commandes.

| Puce | Hôte de DWC3_0 OTG 3.0 | Hôte de DWC3_1 OTG 3.0 |
| --- | --- | --- |
| RK1808 | io -4 0xff384008 0xc | N.A |
| RK3228H RK3328 | io -4 0xff478408 0xc | N.A |

Normalement, un périphérique entre en mode test Tx sans commandes. Dans le tableau 6, RK1808/RK3228H/RK3328 ont besoin de commandes pour entrer manuellement CP1; RK3399/RK3568/RK3588 n'a pas besoin de commande de périphérique.

#### 3.2.6 Procédure Tx pour le périphérique USB3 {#326-usb3-device-tx-procedure}

La procédure de Device Tx suivante utilise un montage de série 90000 Agilent DSO91204A et U7242A. Pour les procédures Tektronix ou LeCroy, consultez leurs guides officiels.

 3.2.6.1 Précautions à prendre pour le dispositif Tx USB3

Cochez d'abord le tableau 6. Le périphérique entre normalement en mode de conformité automatiquement après la connexion; si nécessaire, lancez sa commande lorsque la portée demande CP1. Le périphérique ne doit pas être source de 5 V sur VBUS. Fournir VBUS par la connexion USB U7242A depuis le champ ou PC.

 3.2.6.2 Étapes du dispositif Tx de USB3

Étape 1: configurer le logiciel de test automatisé.

![Chiffre source — PDF p32](/docs/rockchip-usb-sq-test/assets/cn-p032-figure-01.webp)

La figure 28 montre le logiciel V2.01. Le nouveau V3.00.0001 a une interface différente ; configurer le canal comme indiqué ci-dessous.

![Chiffre source — PDF p33](/docs/rockchip-usb-sq-test/assets/cn-p033-figure-01.webp)

Graphique 29. Par défaut, le canal normal intègre un câble de 3 m et un modèle PCB de 5 pouces. Connectez le montage directement au DUT. Un câble physique de plus de 10 cm peut échouer à l'essai Far End; sélectionnez None ou utilisez un câble de moins de 10 cm.

Étape 2: sélectionnez Tous les essais USB3.

![Chiffre source — PDF p33](/docs/rockchip-usb-sq-test/assets/cn-p033-figure-02.webp)

Graphique 30. Sélection des éléments de test.

Étape 3: définissez Automate Test Pattern Change to Auto; laissez d'autres paramètres à leurs valeurs par défaut.

![Chiffre source — PDF p34](/docs/rockchip-usb-sq-test/assets/cn-p034-figure-01.webp)

Graphique 31. Configuration d'essai.

Étape 4: Connectez la portée, le montage et le périphérique comme demandé, y compris l'alimentation 5 V VBUS.

![Chiffre source — PDF p34](/docs/rockchip-usb-sq-test/assets/cn-p034-figure-02.webp)

Graphique 32. Connexions Tx de périphérique.

Étape 5: commencer le test Tx.

5.1 Instructions pour l ' essai du système de retenue pour enfants à risque.

![Chiffre source — PDF p35](/docs/rockchip-usb-sq-test/assets/cn-p035-figure-01.webp)

Graphique 33. Avant le test LFPS, déconnectez le montage USB3 du DUT, cliquez sur OK, puis reconnectez-le.

![Chiffre source — PDF p35](/assets/localized/figures/en/5285c7fadd7ea460f9b4.webp)

Graphique 34. Forme d'onde de référence du LFPS.

5.2 Après le LFPS, modifier les connexions comme demandé pour les essais SSC.

![Chiffre source — PDF p36](/assets/localized/figures/en/c1a38e286095c6b2bd1b.webp)

Graphique 35. Connexions SSC.

5.3 Après SSC, modifier les connexions pour les tests de diagramme et de jitter.

![Chiffre source — PDF p36](/docs/rockchip-usb-sq-test/assets/cn-p036-figure-02.webp)

Graphique 36. Connexions avec un diagramme et un jitter.

5.4 Examiner le rapport d'essai généré automatiquement.

![Chiffre source — PDF p37](/docs/rockchip-usb-sq-test/assets/cn-p037-figure-01.webp)

Graphique 37. Procès-verbal d'essai.

![Chiffre source — PDF p37](/docs/rockchip-usb-sq-test/assets/cn-p037-figure-02.webp)

Graphique 38. Largeur de la boucle.

![Chiffre source — PDF p38](/docs/rockchip-usb-sq-test/assets/cn-p038-figure-01.webp)

Graphique 39. LFPS Répéter l'intervalle de temps.

![Chiffre source — PDF p38](/docs/rockchip-usb-sq-test/assets/cn-p038-figure-02.webp)

Graphique 40. L'œil à canaux courts.

![Chiffre source — PDF p39](/docs/rockchip-usb-sq-test/assets/cn-p039-figure-01.webp)

Graphique 41. L'œil d'extrême fin.

#### 3.2.7 Commandes USB3 Host Tx {#327-usb3-host-tx-commands}

Tableau 7. Commandes de test USB3 Host Tx.

| Puce | Hôte de DWC3_0 OTG 3.0 | Hôte de DWC3_1 OTG 3.0 | Hôte DWC3_2 3.0 |
| --- | --- | --- | --- |
| RK1808 | io -4 0xff384008 0xc io -4 0xfd000430 0x0a010340 | N.A | N.A |
| RK1820 | io -4 0x1025000430 0x0a010340 | N.A | N.A |
| RK3228H RK3328 | -4 0xff478408 0xc io -4 0xff600430 0x0a010340 | N.A | N.A |
| RK3366 | io -4 0xff500430 0x0a010340 | N.A | N.A |
| RK3399 | io -4 0xfe800430 0x0a010340 | io -4 0xfe900430 0x0a010340 | N.A |
| RK3528 | io -4 0xfe500430 0x0a010340 | N.A | N.A |
| RK3562 | io -4 0xfe500430 0x0a010340 | N.A | N.A |
| RK3566 RK3568 | io -4 0xfcc00430 0x0a010340 | io -4 0xfd000430 0x0a010340 | N.A |
| RK3576 | io -4 0x23000430 0x0a010340 | io -4 0x23400430 0x0a010340 | N.A |
| RK3588 RK3588S | io -4 0xfc000430 0x0a010340 | io -4 0xfc400430 0x0a010340 | io -4 0xfcd00430 0x0a010340 |
| RV1126B | io -4 0x215000430 0x0a010340 | N.A | N.A |

RK1808/RK3228H/RK3328 ont deux commandes; la première écrit 0xc pour déclencher manuellement CP1. Normalement, exécutez les deux ensemble. Si la commutation CP0/CP1 échoue, n'écrivez que 0x0a010340, puis écrivez 0xc lorsque CP1 est demandé. Les commandes io s'appliquent à travers les puces et les noyaux. Pour les nœuds du noyau de type C de RK3399 Linux 3.10/4.4, voir la section 3.4.2.

#### 3.2.8 Procédure Tx d'hôte USB3 {#328-usb3-host-tx-procedure}

La source décrit ce qui suit comme une procédure Tx de périphérique de série 90000 Agilent DSO91204A/U7242A, bien qu'elle apparaisse dans la section Hôte. Pour Tektronix ou LeCroy, consultez leurs guides officiels.

 3.2.8.1 USB3 Précautions à prendre pour l'hôte Tx

Connectez d'abord un disque USB3 et vérifiez SuperSpeed dans le journal, puis supprimez-le. L'omission de cette étape peut faire échouer les essais de type A de RK3399. Exécutez la commande Tableau 7 avant de tester. L'hôte fournit 5 V VBUS; le montage ne doit pas le fournir, contrairement aux tests de l'appareil. Le timing des commandes diffère entre le type A et le type C.

 3.2.8.2 Étapes Tx de l'hôte USB3

Étape 1: Configurer le logiciel comme pour les tests de périphériques.

Étape 2: Connectez le montage et la portée, mais ne connectez pas encore l'hôte.

Étape 3 : lors des tests LFPS, la portée demande de déconnecter le montage de l'hôte.

Étape 4: trouver la commande pour la puce et le port dans le tableau 7.

Étape 5 : pour Type-A, lancez la commande avant de vous connecter; pour Type-C, connectez-vous, attendez 2-3 s pour le mode Host, puis lancez la commande.

Étape 6 : Connectez le montage et l'hôte; le mode test démarre automatiquement.

Étape 7 : suivre les autres instructions pour effectuer tous les tests.

#### 3.2.9 Vérification du mode de conformité USB3 Tx {#329-checking-usb3-tx-compliance-mode}

Demande de périphérique Tx : `cat /sys/kernel/debug/usb/xxxx/link_state`, remplaçant xxxx par le nœud de contrôleur USB testé. `Compliance` signifie le mode Device Tx. Pour Host Tx sous Linux 4.19 et précédents, lire xHCI PORTSC avec io: bits [8:5] sont Port Link State (PLS). PLS = 10 (décimal) signifie le mode Conformité (la source l'appelle Périphérique ici). La base dépend de la puce; vérifiez sa MRT. Le décalage est de 0x430. RK3399 Host0 PORTSC est 0xfe800430 et Host1 est 0xfe900430. Linux 5.10 et plus tard exposer un noeud portc pour l'état pratique de l'hôte Tx:

`cat sys/kernel/debug/usb/xhci/xxxx/ports/port02/portsc`, remplaçant xxxx par le nœud de contrôleur xHCI testé. `Link:Compliance mode` signifie mode test Host Tx.

### 3.3 Essai de conformité Rx USB3 {#33-usb3-rx-compliance-test}

Le test électrique USB3 Rx est le test de tolérance du récepteur Jitter. Aucune commande de test n'est nécessaire : une fois la configuration connectée, le contrôleur entre automatiquement en mode Loopback et les tests Rx commencent. La configuration est complexe et dépendante de la portée, donc ce document ne donne pas de procédure Rx détaillée; consultez le manuel de portée. Cela explique seulement l'entrée de Loopback et les contrôles de statut.

#### 3.3.1 Procédure USB3 Rx {#331-usb3-rx-procedure}

Loopback entrée: pendant le sondage.Configuration dans la formation de liaison, détection du bit Loopback dans le testeur , T2 modèle configure automatiquement le USB3 PHY pour le mode Loopback (Figure 42).

![Chiffre source — PDF p42](/docs/rockchip-usb-sq-test/assets/cn-p042-figure-01.webp)

Graphique 42. USB3 Entrée de retour de boucle. Pour les procédures de test de tolérance au jitter récepteur, voir la spécification de test de conformité électrique pour SuperSpeed USB Rev.

1.0a, section TD.1.5 Test de tolérance au déclic du récepteur, qui donne les étapes détaillées du test.

#### 3.3.2 Vérification du mode de retour de boucle USB3 Rx {#332-checking-usb3-rx-loopback-mode}

Demande de périphérique Rx : `cat /sys/kernel/debug/usb/xxxx/link_state`, remplaçant xxxx par le nœud de contrôleur USB testé.

`Loopback` signifie le mode Device Rx. Pour Host Rx sous Linux 4.19 et précédents, lire xHCI PORTSC avec io: bits [8:5] PLS = 11 (décimal) moyenne du mode Loopback. Vérifiez la puce TRM pour la base; le décalage est 0x430. RK3399 Host0 PORTSC = 0xfe800430, Host1 = 0xfe900430. Sur Linux 5.10 et plus tard utiliser `cat sys/kernel/debug/usb/xhci/xxxx/ports/port02/portsc`, remplacer xxxx par le nœud xHCI réel. `Link:Test mode` signifie le mode Host Rx.

### 3.4 Problèmes et solutions de conformité USB3 {#34-usb3-compliance-problems-and-solutions}

#### 3.4.1 Le dispositif ne peut pas entrer en mode Tx {#341-device-cannot-enter-tx-mode}

USB3 Le périphérique entre normalement en mode Tx sans commande. Sinon, mesurez d'abord VBUS. La spécification de Conformité de l'Appareil Tx interdit à l'Appareil d'auto-approvisionner VBUS 5 V; ce faisant, empêche l'entrée automatique de Conformité. Le montage doit fournir VBUS : connecter son port USB à la portée ou PC avec un câble USB.

#### 3.4.2 Numéros RK3399 USB3 {#342-rk3399-usb3-issues}

1. RK3399 Type-A Host ne peut pas entrer dans Tx : insérer un disque USB3 avant de tester comme décrit dans les précautions de l'hôte Tx; sinon, l'entrée peut échouer. Supprimez également `snps,usb3-warm-reset-on-resume-quirk` des nœuds DTS `usbdrd_dwc3_0` et `usbdrd_dwc3_1`.

2. RK3399 Type-C Host ne peut pas entrer Tx : normalement la procédure Host Tx fonctionne. Vérifiez VBus si elle échoue; VBus à fonctionnement permanent peut empêcher l'entrée. Méthode 1: faire VBus logiciel contrôlé, sans 5 V par défaut et 5 V seulement après avoir fixé un câble de type C à type A. Méthode 2: régler le DTS correspondant `dr_mode` à `"host"`.

3. RK3399 Type-A Host ne peut pas entrer Rx Loopback : d'abord insérer un disque USB3 et confirmer SuperSpeed dans le journal de série, prouvant que le firmware supporte USB3. Enlever le disque et commencer à tester. Sans cette étape, le type-A peut ne pas entrer dans Loopback.

4. RK3399 Linux 3.10/4.4 Procédure USB3 Host Tx.

Note: s'applique uniquement à RK3399.

1. RK3399 Linux 3.10 / début Linux 4.4. Pour l'orientation normale/inverse du type C0, utilisez les commandes suivantes : première/seconde; pour le type C1 utilisez le troisième/quatrième :

```sh
echo test_u3 > /sys/kernel/debug/usb@fe800000/host_testmode
echo test_flip_u3 > /sys/kernel/debug/usb@fe800000/host_testmode
echo test_u3 > /sys/kernel/debug/usb@fe900000/host_testmode
echo test_flip_u3 > /sys/kernel/debug/usb@fe900000/host_testmode
```

2. RK3399 plus récent Linux 4.4: Type-C0 normal/réversé utilise les commandes 1/2, Type-C1 commandes 3/4. La dernière requête vérifie l'entrée. U2: test_packet signifie mode d ' essai U2; U3: mode de conformité signifie mode d ' essai U3; U3: mode < < UNKNOWN > > signifie < < non en mode d ' essai > > .

```text
echo test_u3 > /sys/devices/platform/usb0/host_testmode
echo test_flip_u3 > /sys/devices/platform/usb0/host_testmode
echo test_u3 > /sys/devices/platform/usb1/host_testmode
echo test_flip_u3 > /sys/devices/platform/usb1/host_testmode
cat /sys/kernel/debug/usb3 控制器节点/host_testmode
U2: test_packet // means that U2 in test mode
U3: compliance mode // means that U3 in test mode
```

#### 3.4.3 Numéros RK1808 USB3 {#343-rk1808-usb3-issues}

1. RK1808 Type-A USB3 Host ne peut pas entrer Rx Loopback : désactiver hub autosuspend dans le logiciel en utilisant la modification suivante.

```text
diff --git a/drivers/usb/core/usb.c b/drivers/usb/core/usb.c
index 36e5098..0b2930d 100644
--- a/drivers/usb/core/usb.c
+++ b/drivers/usb/core/usb.c
@@ -66,7 +66,7 @@ int usb_disabled(void)
 EXPORT_SYMBOL_GPL(usb_disabled);

 #ifdef CONFIG_PM
-static int usb_autosuspend_delay = 2;          /* Default delay value,
+static int usb_autosuspend_delay = -1;         /* Default delay value,
```

#### 3.4.4 Numéros RK3588 USB3 {#344-rk3588-usb3-issues}

Les tests RK3588 USB3 Tx/Rx sur Linux 5.10 nécessitent les précautions suivantes.

1. Avant l'essai de type C0, désactivez le contrôleur automatiquement:

```text
echo on > /sys/devices/platform/usbdrd3_0/fc000000.usb/power/control
```

2. Pour les tests Host Type-C, connectez d'abord le montage Type-C au port, attendez 2-3 secondes pour le changement automatique d'Host, puis lancez la commande Host dans le tableau 7.

3. Si Rx ne peut pas entrer automatiquement Loopback, ajoutez `snps,dis_u3_susphy_quirk;` à la configuration du contrôleur DTS DWC3.

4. Type-C0 Appareil Tx: `cat /sys/kernel/debug/usb/fc000000.usb/link_state`; `Compliance` confirme le mode test.

5. Type-C0 Appareil Rx: `cat /sys/kernel/debug/usb/fc000000.usb/link_state`; `Loopback` confirme le mode test.

6. Host Tx, en utilisant Type-C1 comme exemple : `cat sys/kernel/debug/usb/xhci/xhci-hcd.8.auto/ports/port02/portsc`; `Link:Compliance mode` confirme le mode Host Tx.

7. Host Rx, en utilisant Type-C1 comme exemple : `cat sys/kernel/debug/usb/xhci/xhci-hcd.8.auto/ports/port02/portsc`; `Link:Test mode` confirme le mode Host Rx.

## 4. Essai de conformité de la USB3 HUB {#4-usb3-hub-compliance-test}

Annotations de script: l'exemple USB2 a quatre HUB, sélectionne HUB[2] puis le port 2, et quitte avec q. L'exemple USB3 sélectionne 0 pour le SuperSpeed HUB, puis 1 pour le port1 (2 pour le port2, et ainsi de suite); q termine les essais. La sortie du terminal original et les annotations chinoises restent inchangées.

La conformité USB3 HUB couvre les ports en amont et en aval, mais les applications pratiques ne testent généralement que les ports en aval accessibles aux utilisateurs, qui sont le sujet ici. Les puces courantes sont les suivantes : GL352x, VL812, VL813, USB5734, RTS5411 et CYPRESS HX3. Contrairement aux tests HUB USB2, la conformité de Rockchip USB3 HUB utilise uniquement des scripts.

1. Téléchargez et compilez le script de test. Source: https://redmine.rockchip.com.cn/documents/113 , fichier USB_HUB_Compliance_Test_Script.

2. Exécutez le script : l'exemple teste GL3523 sur RK3399. (1) Poussez le script sur Android avec adb. (2) Changez les permissions linux-eye. (3) Exécutez-le pour entrer dans le mode de test de port de USB3 HUB. (3.1) Identifier le HUB testé à partir du log du noyau.

```text
adb push C:\Users\user\Desktop\linux-eye /data
root@rk3399:/data # chmod 777 linux-eye
```

```text
[  139.427845] usb 6-1: new SuperSpeed USB device number 2 using xhci-hcd
[  139.445641] usb 6-1: New USB device found, idVendor=05e3, idProduct=0612
[  139.445708] usb 6-1: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[  139.445738] usb 6-1: Product: USB3.0 Hub
[  139.445763] usb 6-1: Manufacturer: GenesysLogic
[  139.452409] usb 5-1: new high-speed USB device number 2 using xhci-hcd
[  139.463572] hub 6-1:1.0: USB hub found
[  139.465861] hub 6-1:1.0: 4 ports detected
[  139.589854] usb 5-1: New USB device found, idVendor=05e3, idProduct=0610
[  139.589920] usb 5-1: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[  139.589950] usb 5-1: Product: USB2.0 Hub
[  139.589975] usb 5-1: Manufacturer: GenesysLogic
[  139.607244] hub 5-1:1.0: USB hub found
[  139.609146] hub 5-1:1.0: 4 ports detected
```

3.2 Exécuter le script d ' essai.

```text
root@rk3399:/ # ./data/linux-eye

LinuxEye - select one of the following hub for testing.

        [ 0]    4-port Super-Speed hub at tier 2 of Bus 6
                (VID: 05E3, PID: 0612, Address: 2)

        [ 1]    4-port High-Speed hub at tier 2 of Bus 5
                (VID: 05E3, PID: 0610, Address: 2)

    Please enter [0 ~ 1] to select a hub or 'q' to quit: 0 （输⼊0，表⽰测试super-speed）
                [ 1] is open
                [ 2] is open
                [ 3] is open
                [ 4] is open
    Please enter [1 ~ 4] to select a port or 'q' to quit: 1 （输⼊1，表⽰测试USB3 HUB
port1，如果测试port2，则输⼊2，以此类推）
    device file /dev/bus/usb/006/002 opened successfully
           Port (1) Status: 02A0
    LinuxEye - Start testing port 1 of device 2 on bus 6    （开始测试）
                Type 'q' to stop the test: q                （测试结束，输⼊q，退出）
```

(3.3) Répéter pour les autres ports en aval de USB3 HUB.

## 5. Outil de QS USB Rockchip {#5-rockchip-usb-sq-tool}

Rockchip USB SQ Tool est Rockchip , un débogueur USB PHY de signal intégré. Il interroge les commandes de test, ajuste les signaux PHY dynamiquement et génère le code de pilote PHY à partir des résultats de réglage. Voir Rockchip_Introduction_USB_SQ_Tool_CN. Téléchargement: https://redmine.rockchip.com.cn/documents/113 .

## 6. Références {#6-references}

1. Spécifications USB 2.0

2. Spécifications USB 3.1

3. Option de test de conformité N5416A USB 2.0

4. Essai de la qualité du périphérique haute vitesse de USB2.0

5. Kit d'essai de type C avec touches N7015A-16A

6. Spécifications d'essai de conformité électrique USB 2.0 Version 1.07

7. Spécifications de test de conformité électrique pour les superSpeed USB Rev. 1,0a

{% endraw %}
