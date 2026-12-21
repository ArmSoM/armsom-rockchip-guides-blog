---
title: 'Outil USB SQ Rockchip: USB2.0/USB3.1 Intégration de code et de tuning PHY'
description: 'Outil USB SQ Rockchip: USB2.0/USB3.1 Intégration de code et de tuning PHY — V1,8.0'
excerpt: 'Outil USB SQ Rockchip: USB2.0/USB3.1 Intégration de code et de tuning PHY'
translation_key: 165-rockchip-usb-sq-tool
slug: 165-rockchip-usb-sq-tool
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
- Signal
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Outil USB SQ Rockchip: USB2.0/USB3.1 Intégration de code et de tuning PHY

Référence de plate-forme ArmSoM de chinois RK-SM-YF-195 V1,8.0. La source liste Linux 4.4/4.19/5.10/6.1 et RT-Thread; le support puce/port est détaillé ci-dessous. Vérifier le tableau ArmSoM, le BSP et le pilote PHY; chaque tableau n'est pas pris en charge. Il n'existe pas de PDF anglais dans la paire fournie; les traductions en anglais/russe/allemandes utilisent les 13 chiffres chinois. La source explique que les manuels PHY ne sont pas publiés et que les TRM ne disposent pas de registres PHY détaillés; l'outil simplifie le débogage en fournissant des commandes de test de conformité et d'accord et en générant un code de référence PHY-driver. Aucun accordage ou essais matériels n'a été effectué.

Mises en garde sur la source : §3.13 RK3562 se termine par `]` plutôt que `}` ; la page source le confirme, donc elle est conservée et n'est pas directement compilable. Les exemples d'ellipsie au §3.25/3.26 ne sont pas des patchs complets. La liste de la norme §2.1 USB3.1 omet RK3588S mais le tableau 2 l'inclut; les deux sont conservés et le support réel nécessite une confirmation. TXPREEMPPLUSE est conservé tel qu'écrit. Le texte de l'outil dans les figures chinoises n'est pas redessiné. Les valeurs de paramètres plus grandes ne sont pas automatiquement meilleures.

[ArmSoM Docs](https://docs.armsom.org/) · [Outil de SQ USB pour puces de poche](https://redmine.rock-chips.com/documents/113)

## 1. Rockchip USB PHY réglage du signal {#1-rockchip-usb-phy-signal-tuning}

Les problèmes de qualité du signal USB dans les applications réelles peuvent être résolus en améliorant le circuit matériel ou en harmonisant les registres USB PHY dans les logiciels. Dans les deux cas, mesurez d'abord le diagramme des yeux USB et utilisez son rapport pour l'analyse et le réglage. Rockchip USB SQ Tool fournit un réglage logiciel pour les tests oculaires ratés, les défaillances de dénombrement causées par la qualité du signal ou les différences de tension d'alimentation PHY, les déconnexions inattendues et l'incapacité à détecter le débranchement. Les problèmes de signalisation dépendent fortement du matériel, y compris les câbles faibles/longs et l'impédance excessive des traces ou des câbles. Améliorer le matériel d'abord; considérer le réglage logiciel seulement lorsque l'amélioration matérielle n'est pas disponible.

## 2. Interface de l'outil SQ USB Rockchip {#2-rockchip-usb-sq-tool-interface}

### 2.1 Fenêtre principale {#21-main-window}

Prises en charge de l'accordage USB 2.0 RK1808, RK1820, RK2116, RK2118, RK3036, RK312X, RK3228, RK3288, RK3308, RK3308B-S, RK3326, RK3326S, RK3328, RK3399, RK3506, RK3528, RK3562, RK3566, RK3568, RK3576, RK3588, RK3588S, RV1103, RV1103B, RV1106, RV1109, RV1126, RV1126B, RV1126B-P, PX30 et PX30S. RK3328 actuellement ne supporte que USB2 ,0 OTG et HOST, pas la USB3 - Oui. Prises en charge de l'accordage USB 3.1 RK1808, RK1820, RK3399, RK3528, RK3562, RK3566, RK3568, RK3576, RK3588 et RV1126B ; d'autres plateformes sont prévues après développement/validation. L'outil fonctionne uniquement sous Windows. Téléchargement de la source : https://redmine.rock-chips.com/documents/113 - Oui. Ouvrez Rockchip USB SQ Tool.exe; le sélecteur de plate-forme dans la figure 1 apparaît. Sélectionnez un bouton de plate-forme pour ouvrir sa fenêtre de réglage.

![Figure d'interface à partir de la source chinoise](/docs/rockchip-usb-sq-tool/assets/cn-p006-figure-01.webp)

Graphique 1. Fenêtre principale de l'outil SQ USB. Certaines plateformes partagent la même interface de réglage PHY, donc on représente le groupe. Tableaux 1 et 2 cartes USB2.0 et USB3.1 plates-formes vers leurs interfaces exemple.

Tableau 1. Exemples d'interface USB2.0 PHY.

| Plateforme | Exemple d'interface de réglage PHY |
| --- | --- |
| RK1808 | RK1808 USB2.0 Interface de réglage |
| RK3036、RK312X、RK3228、RK3308、RK3326、RK3328 、RK3399、PX30 | RK3399 USB2.0 Interface de réglage |
| RK1820、RK3308B-S、RK3326S、RK3506、RK3528、RK3562、RK3566、 RK3568、RV1126B、RV1126B-P、PX30S | RK3568 USB2.0 Interface de réglage |
| RK3576、RK3588、RK3588S | RK3588 USB2.0 Interface de réglage |
| RK2116、RK2118、RV1103、RV1103B、RV1106 | RV1106 USB2.0 Interface de réglage |
| RV1109、RV1126 | RV1109 USB2.0 Interface de réglage |

Tableau 2. Exemples d'interface USB3.1 PHY.

| Plateforme | Exemple d'interface de réglage PHY |
| --- | --- |
| RK1808 | RK1808 USB3.1 Interface de réglage |
| RK1820 | RK1820 USB3.1 Interface de réglage |
| RK3399 | RK3399 USB3.1 Interface de réglage |
| RK3528、RK3562、RK3566、RK3568、RV1126B | RK3528 USB3.1 Interface de réglage |
| RK3576、RK3588、RK3588S | RK3588 USB3.1 Interface de réglage |

Suivez l'ordre de réglage indiqué dans l'outil. Passez à l'étape suivante seulement si les étapes antérieures n'améliorent pas le résultat ou ne satisfont pas aux exigences; les étapes ayant un effet négligeable peuvent être ignorées. Le réglage du signal comporte des risques : ne pas s'ajuster aveuglément. Idéalement, observez le diagramme oculaire tout en apportant des changements modérés; arrêtez lorsque les exigences sont satisfaites, car les paramètres plus grands ne sont pas nécessairement meilleurs. Les utilisateurs doivent évaluer eux-mêmes le risque.

### 2.2 Interface de réglage RK1808 USB2.0 {#22-rk1808-usb20-tuning-interface}

Le réglage RK1808 USB2.0 a les mêmes paramètres que RK3568. Contrairement à RK3568, ses registres PHY ont des bits write_enable de 16 bits supérieurs, donc la lecture des valeurs initiales est inutile. Les descriptions des paramètres sont dans la sous-section RK3568 USB2.0.

![Figure d'interface à partir de la source chinoise](/assets/localized/figures/en/1ee969962805c20a4dcf.webp)

Graphique 2. Interface de réglage des PHY RK1808 USB2.0

### 2.3 Interface de réglage RK3399 USB2.0 {#23-rk3399-usb20-tuning-interface}

RK3399 USB2.0 supporte TYPE-C0, TYPE-C1, HOST0 et HOST1. Étapes d'alignement:

1. Sélectionnez l'interface de test à gauche de la case rouge 1 ; le champ droit génère automatiquement sa commande de test SQ.

2. Sélectionnez les paramètres dans la case rouge 2. Pré-accentuation est sélectionnée à l'aide de cases à cocher; d'autres éléments utilisent des contrôles comme la case 4, acceptant des valeurs dactylographiées ou des boutons haut/bas. Chaque article indique sa gamme et sa description valides.

3. Choisissez les paramètres et appuyez sur Confirmer dans la case rouge 3. Le champ adjacent génère des commandes io, et le code Output dans la case 5 génère du code de référence.

![Figure d'interface à partir de la source chinoise](/assets/localized/figures/en/bb34ee32a153682f7f7d.webp)

Graphique 3. RK3399 USB2.0 PHY Interface de réglage des signauxRK3399 USB2.0 paramètres de réglage des signaux. 

Tableau 3. Paramètres de réglage du signal RK3399 USB2.0

| Paramètre | Descriptif |
| --- | --- |
| Pré-accentuation | Ajuster la pré-accentuation du Tx du SH |
| Taux de gluttage | Ajuster la vitesse de l'œil de Tx HS |
| Tension de rémunération | Régler l'étalonnage de tension HS Tx; le relever augmente la hauteur des yeux |
| Rémunération actuelle | Régler l'étalonnage du courant Tx du SH; le relever augmente la hauteur des yeux |
| Force pré-accentuée | Régler la résistance pré-emphase du HS Tx |
| Percée ODT &amp; Résistance du pilote | Réglage automatique de la résistance dans le circuit de compensation pour régler la hauteur des yeux |
| Équeil | Ajuster le seuil de la HS Rx scuuelch |
| Déconnecter la détection HOST | Régler le seuil de déconnexion du SH; HOST seulement |

### 2.4 Interface de réglage RK3568 USB2.0 {#24-rk3568-usb20-tuning-interface}

RK3568 USB2.0 prend en charge les systèmes OTG, HOST1, HOST2 et HOST3. Étapes d'alignement:

1. Sélectionnez l'interface de test à gauche de la case rouge 1 ; le champ droit génère automatiquement sa commande de test SQ.

2. Les registres RK3568 USB2.0 PHY ne sont pas dotés de bits write_enable de 16 bits supérieurs. Pour éviter de changer des bits non liés ou non adaptés, lisez la valeur initiale du registre en utilisant la commande dans la case rouge 2 et entrez-la dans le champ de valeur initiale à sa droite.

3. Sélectionnez les paramètres dans la case rouge 3. Pré-accentuation utilise des cases à cocher; d'autres articles utilisent des contrôles comme la case 5, avec des boutons d'entrée manuelle ou vers le haut/vers le bas. Chaque article fournit la gamme et la description.

4. Appuyez sur Confirmer dans la case rouge 4. Le champ adjacent génère des commandes io et Code Output dans la case 6 génère du code de référence. Important : le champ valeur initiale contient des valeurs par défaut. Si ces valeurs par défaut ne sont pas remplacées manuellement, elles peuvent affecter le réglage. Lisez toujours la valeur courante du registre et entrez-la avant de tester.

![Figure d'interface à partir de la source chinoise](/assets/localized/figures/en/84f1861ff683aea3953a.webp)

Graphique 4. Interface PHY RK3568 USB2.0. Quatre catégories sont fournies : SQ, seuil squauelch, seuil de déconnexion et B_Sessionvalid. SQ ajuste la pré-emphase, la hauteur des yeux, la vitesse de chute et la force de propulsion. Le tableau 4 énumère les paramètres.

| Paramètre | Descriptif |
| --- | --- |
| Pré-accentuation | Ajuster la pré-accentuation du Tx du SH |
| Hauteur des yeux | Régler la hauteur des yeux HS Tx |
| Valeur HST ODT | Régler la résistance 45-. Une entrée plus élevée réduit la résistance et augmente la hauteur des yeux, mais augmente également le taux de chute du FS/LS |
| Taux de gluttage | Ajuster la vitesse de l'éjaculage des yeux du SH; l'effet est faible |
| Équeil | Ajuster le seuil de la HS Rx scuuelch |
| Déconnecter la détection HOST | Régler le seuil de déconnexion; HOST seulement |
| B_Session Valable | Régler le seuil de VBUS DET; Appareil seulement |

RK3568 USB2.0 scuuelch : un câble long, de mauvaise qualité ou de haute impédance peut empêcher le dénombrement d'un dispositif à grande vitesse. Le seuil de bruit PHY est généralement 150mV. L'atténuation des câbles peut réduire les signaux valides sous 150mV, ce qui les traite comme du bruit. Le réglage de Squelch peut abaisser modérément le seuil, généralement à 125mV ou 112.5mV.

Seuil de déconnexion RK3568 : utiliser le réglage de détection Host Disconnect. Les journaux de pièces jointes de Rockchip sont les suivants :

```text
[ 1204.092638] usb 1-1: new high-speed USB device number 3 using ehci-platform
[ 1204.280373] usb 1-1: New USB device found, idVendor=058f, idProduct=6387, bcdDevice= 1.04
[ 1204.280449] usb 1-1: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 1204.280476] usb 1-1: Product: Mass Storage
[ 1204.280498] usb 1-1: SerialNumber: FA45A19C
```

Log de déconnexion typique de Rockchip Host :

```text
[ 985.341233] usb 1-1: USB disconnect, device number 2
```

1) Le débranchement d'un périphérique USB2.0 n'est pas détecté. Si la suppression ne produit pas de journal de déconnexion, essayez les améliorations suivantes :

1. Activer la pré-accentuation de l'EOP, désactivée par défaut dans le SDK, comme le montre la figure 5.

![Figure d'interface à partir de la source chinoise](/assets/localized/figures/en/38a55f524ce61936f05d.webp)

Graphique 5. Mise en évidence préalable de l'EOP.

2. Réduire le seuil de déconnexion de l'hôte. Certaines puces Rockchip n'ont pas de réglage EOP : sautez l'étape 1 selon l'interface d'outil actuelle. Sinon, effectuer l'étape 2 en plus de l'étape 1 seulement si l'étape 1 ne donne aucune amélioration claire. Une réduction excessive du seuil peut provoquer des déconnexions spontanées pendant l'utilisation normale; évaluer ce risque.

2) Déconnection inattendue de USB2.0 pendant le fonctionnement normal : essayez d'augmenter le seuil de déconnexion de l'hôte. Chaque déconnexion n'est pas liée au seuil; les défauts ou les conditions matérielles des appareils sont souvent responsables, alors ne pas s'aligner aveuglément. La pré-accentuation de l'EOP est déjà désactivée par défaut dans le SDK; aucune écriture supplémentaire invalidante n'est nécessaire. Des augmentations excessives des seuils peuvent empêcher la détection de débranchement.

RK356X Le réglage B_Sessionvalid s'adresse à un PC qui ne reconnaît pas un périphérique USB (ADB/MTP) ou qui le perd après détection. Essayez d'abaisser le seuil de décision de tension : par défaut 3'b000; les paramètres de source recommandés sont 3'b111 (7) ou 3'b101 (5).

Trois principales causes matérielles de défaillance de connexion de l'appareil: faible VBUS (en dessous de 4.7V cause généralement des problèmes); ondulation excessive USB_AVDD1V0 ou le relèvement à 1.2V, empêchant une détection valide Bvalid; ondulation excessive de tension logique, perturbant le contrôleur.

### 2.5 Interface de réglage RK3588 USB2.0 {#25-rk3588-usb20-tuning-interface}

RK3588 USB2.0 supporte TYPE-C0, TYPE-C1, USB2.0 HOST0 et USB2.0 HOST1. Étapes :

1. Sélectionnez l'interface de test à gauche de la case rouge 1 ; le champ droit génère automatiquement sa commande de test SQ.

2. Sélectionnez les paramètres dans la case rouge 2 en tapant ou en utilisant des boutons haut/bas. Chaque article indique sa portée et sa description.

3. Choisissez les paramètres et appuyez sur Confirmer dans la case rouge 2. Le champ adjacent génère des commandes io, et le code Output dans la case 3 génère du code de référence.

![Figure d'interface à partir de la source chinoise](/assets/localized/figures/en/370bda39ef8a8d498fef.webp)

Graphique 6. RK3588 USB2.0 PHY Interface de réglage des signauxRK3588 USB2.0 paramètres de réglage des signaux. 

Tableau 5. Paramètres de réglage du signal RK3588 USB2.0

| Paramètre | Descriptif |
| --- | --- |
| TXRISE | Ajuster le taux de chute du Tx HS pour changer les temps d'augmentation/d'effondrement |
| TXPREEMPAMP | Régler le courant pré-accentuateur HS Tx |
| TXPREEMPPLUSE | Régler le cycle d'essai pré-accentuation; ne s'applique qu'avec TXPREEMPAMP TUNE activé |
| TXHSXV | Régler la tension de croisement HS Tx DP/DM; aucun changement évident |
| TXVREF | Régler la tension HS Tx DC; modifier visiblement l'amplitude des yeux |
| TXRES | Régler l'impédance Tx du SH; modifier l'amplitude et les temps de montée/d'arrivée |
| TXFSLS | Régler l'impédance FS/LS Tx; modifier l'amplitude, les temps de montée/d'arrivée, la tension de croisement et le cycle de service |
| DÉTECTION HÔTE DISCONNECT | Régler le seuil de déconnexion; HOST seulement |

### 2.6 RV1106 USB2.0 Interface de réglage {#26-rv1106-usb20-tuning-interface}

RV1106 USB2.0 supporte la pré-emphase, sa résistance, ODT, hauteur des yeux, squuelch, Bvalid et seuils de déconnexion. RV1103 et RV1103B ne possèdent pas de broche de paquet VBUS DET et ne peuvent donc pas régler Bvalid ; d'autres options correspondent à RV1106.

![Figure d'interface à partir de la source chinoise](/assets/localized/figures/en/d3a9f7d9ed3cd96bf660.webp)

Graphique 7. Interface de réglage des PHY RV1106 USB2.0

Tableau 6. Paramètres de réglage du signal RV1106 USB2.0

| Paramètre | Descriptif |
| --- | --- |
| Pré-accentuation | Régler la pré-accentuation du Tx HS; activé par défaut |
| Force pré-accentuée | Régler la résistance de pré-emphase du HS Tx; le registre n'est efficace que lorsque la préemphase est activée |
| Valeur HST ODT | Régler la résistance à l'ODT 45. Une entrée plus élevée réduit la résistance et augmente la hauteur des yeux sans affecter la vitesse de chute du FS/LS |
| Hauteur des yeux | Réglez la hauteur des yeux HS Tx. Le réglage 4:470mV nécessite également une tension logique de puce &gt; 850mV |
| Équeil | Ajuster le seuil de la HS Rx scuuelch |
| BValide | Régler le seuil de VBUS DET; Appareil seulement |
| Déconnecter la détection HOST | Régler le seuil de déconnexion; HOST seulement |

### 2.7 RV1109 USB2.0 Interface de réglage {#27-rv1109-usb20-tuning-interface}

RV1109 USB2.0 supporte la vitesse de déplacement, la hauteur des yeux, le squuelch et le seuil de déconnexion. RV1126 a les mêmes options.

![Figure d'interface à partir de la source chinoise](/assets/localized/figures/en/8334c5bb4fd76c520bf9.webp)

Graphique 8. Interface de réglage des PHY RV1109 USB2.0



Tableau 7. Paramètres de réglage du signal RV1109 USB2.0

| Paramètre | Descriptif |
| --- | --- |
| Taux de gluttage | Ajuster la vitesse de l'œil de Tx HS |
| Hauteur des yeux | Régler la hauteur des yeux HS Tx |
| Équeil | Ajuster le seuil de la HS Rx scuuelch |
| Déconnecter la détection HOST | Régler le seuil de déconnexion; HOST seulement |

### 2.8 RK1808 USB3.1 Interface de réglage {#28-rk1808-usb31-tuning-interface}

RK1808 USB3.1 supporte la tension du pilote Tx, la balance du pilote Tx et la résistance pré-accentuée du pilote Tx.

![Figure d'interface à partir de la source chinoise](/docs/rockchip-usb-sq-tool/assets/cn-p018-figure-01.webp)

Graphique 9. Interface de réglage de PHY RK1808 USB3.1

Tableau 8. Paramètres de réglage du signal RK1808 USB3.1

| Paramètre | Descriptif |
| --- | --- |
| Tension du pilote TX | Tension de sortie Tx en mode commun des signaux différentiels TXP/TXN |
| Volet du pilote TX | Volet de pilote Tune Tx |
| Résistance du pilote à la pré-accentuation TX | Résistance du pilote à la pré-accentuation Tune Tx |

### 2.9 RK1820 USB3.1 Interface de réglage {#29-rk1820-usb31-tuning-interface}

RK1820 USB3.1 prend en charge le Txswing complet et le Txmargin, le Low Swing et le Txmargin, le De-emphasis Tx et le niveau Boost. Étapes :

1. RK1820 USB3.1 prend en charge la configuration de l'ID PHY. Lisez le registre en utilisant la commande dans la case rouge 1, puis entrez la valeur dans le champ valeur du registre; sinon une erreur est signalée.

2. Appuyez sur Démarrer dans la case rouge 2 pour activer les boutons Confirmer.

3. Choisissez les paramètres et appuyez sur Confirmer dans la case rouge 3. Le champ adjacent génère des commandes io, et le code Output dans la boîte Code Output génère du code de référence.

![Figure d'interface à partir de la source chinoise](/assets/localized/figures/en/b271cdd3e8649ee2da49.webp)

### 2.10 RK3399 USB3.1 Interface de réglage {#210-rk3399-usb31-tuning-interface}

RK3399 USB3.1 prend en charge OTG0 et OTG1. Étapes :

1. Sélectionnez l'interface de test à gauche de la case rouge 1 ; le champ droit génère automatiquement sa commande de test SQ.

2. RK3399 USB3.1 détecte les deux orientations du type C. Avec le câble Type-C correctement attaché, lisez le registre d'orientation en utilisant la commande dans la case 2 et entrez sa valeur; sinon une erreur apparaît.

3. Appuyez sur le début dans la case 3. La sélection d'interface dans la case 1 devient indisponible et Confirmer dans la case 5 devient active.

4. RK3399 USB3.1 Les registres PHY ne sont pas dotés de bits write_enable de 16 bits supérieurs. Pour éviter de modifier des bits non liés ou non adaptés, lisez la valeur initiale du registre en utilisant la commande dans la case rouge 4 et entrez-la dans le champ de valeur initiale à sa droite.

5. Choisissez les paramètres et appuyez sur Confirmer dans la case rouge 5. Le champ adjacent génère des commandes io, et le code Output dans la case 6 génère du code de référence.

![Figure d'interface à partir de la source chinoise](/assets/localized/figures/en/cfba2426ee4f2b3c2be6.webp)

Graphique 10. RK3399 USB3.1 Interface de réglage des signaux PHYRK3399 USB3.1 paramètres de réglage des signaux. 

Tableau 9. Paramètres de réglage du signal RK3399 USB3.1

| Paramètre | Descriptif |
| --- | --- |
| NIVEAU DE LA BOISSANCE | Régler le niveau de boost Tx |

### 2.11 Interface de réglage RK3528 USB3.1 {#211-rk3528-usb31-tuning-interface}

RK3528 USB3.1 prend en charge le Txswing complet et le Txmargin, le Low Swing et le Txmargin, le De-emphasis Tx et le niveau Boost. RK3562 et RK3568 partagent ces options.

![Figure d'interface à partir de la source chinoise](/assets/localized/figures/en/c4de060c0f443eb7b3b9.webp)

Graphique 11. Interface de réglage de PHY RK3528 USB3.1

Tableau 10. Paramètres de réglage du signal RK3528 USB3.1

| Paramètre | Descriptif |
| --- | --- |
| Txswing complet et TXmargin | Réglage complet de la swing/de la txmargine: TX_SWING et TX_MARGIN[2:0] contrôlent conjointement l'amplitude de sortie Tx |
| Bas balançoire et Txmargin | Bas swing/Txmargin tuning; même fonction que Full Tx swing, différents niveaux |
| TX Dé-accentuation | Configurer le niveau de désemphase de l'émetteur |
| Niveau de rappel | Régler le niveau de boost Tx |

### 2.12 Interface de réglage RK3588 USB3.1 {#212-rk3588-usb31-tuning-interface}

RK3588 USB3.1 couvre le réglage USB3-OTG0 (USB3&amp;Dp CombPhy0), USB3-OTG1 (USB3&amp;Dp CombPhy1) et USB3-HOST2 (USB3&amp;PCIE&amp;SATA CombPhy). Étapes :

1. Sélectionnez l'interface de test à gauche de la case rouge 1 ; le champ droit génère automatiquement sa commande de test SQ.

2. Pour USB3-OTG0/1, lisez d'abord le registre d'orientation de CombPhy0/1 en utilisant la case 2, puis entrez sa valeur. Il doit correspondre à 0xCx ou 0x3x, sinon une erreur apparaît. Si la lecture échoue (habituellement avec le type C), attachez un câble USB au port sous test, donc CombPhy0/1 est actif, puis relisez.

3. Pour USB3-HOST2 case 2 et appuyez sur START dans la case 3.

4. Après START, USB3-OTG0/1 active les boutons Confirmer côté gauche dans la case 5 et désactive les boutons USB3-HOST2 côté droit dans la case 6; la sélection HOST2 inverse cela.

5. RK3588 USB3.1 Les registres PHY ne sont pas dotés de bits write_enable de 16 bits supérieurs. Pour éviter de modifier des bits non liés ou non adaptés, lisez la valeur initiale du registre en utilisant la commande dans la case rouge 4 et entrez-la dans le champ de valeur initiale à sa droite.

6. Choisissez les paramètres et appuyez sur Confirmer dans la case rouge 5. Le champ adjacent génère des commandes io, et le code Output dans la case 7 génère du code de référence.

![Figure d'interface à partir de la source chinoise](/assets/localized/figures/en/a230a04adf4e2fbb29af.webp)

Graphique 12. RK3588 USB3.0 PHY Interface de réglage des signauxRK3588 USB3.1 paramètres de réglage des signaux. 

Tableau 11. Paramètres de réglage du signal RK3588 USB3.1

| Paramètre | Descriptif |
| --- | --- |
| Niveau du robinet principal du pilote TX(USB3-OTG) | Régler la tension SS Tx |
| Contrôle du courant de Pmos TX(USB3-OTG) | Régler le courant SS Tx; utiliser seulement si le réglage de la tension est insuffisant |
| Dé-accentuation TX(USB3-OTG) | Régler la désemphase SS Tx |
| Taux de rainure TX(USB3-OTG) | Régler la vitesse de déplacement du SS Tx |
| Txswing complet et TXmargin(USB3-HOST) | Réglage complet de la swing/de la txmargine: TX_SWING et TX_MARGIN[2:0] contrôlent conjointement l'amplitude de sortie Tx |
| Bas balançoire et Txmargin(USB3-HOST) | Bas swing/Txmargin tuning; même fonction que Full Tx swing, différents niveaux |
| TX De-emphasis(USB3- HOST) | Configurer le niveau de désemphase de l'émetteur |

## 3. Code de réglage USB PHY généré {#3-generated-usb-phy-tuning-code}

### 3.1 RK1808 USB2.0 PHY {#31-rk1808-usb20-phy}

Ajouter le code de réglage RK1808 USB2.0 dans `rk1808_usb2phy_tuning()` dans `kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`.

```text
static int rk1808_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* OTG/Host PHY Tuning Code */
}
```

### 3.2 RK1820 USB2.0 PHY {#32-rk1820-usb20-phy}

Ajouter le code de réglage RK1820 USB2.0 dans `HAL_USB_HsPhyInit()` dans `bsp/rockchip/common/hal/lib/hal/src/hal_usb_phy.c`.

```text
HAL_Status HAL_USB_HsPhyInit(uint8_t id)
{
    ...
#elif defined(SOC_RK1820)
    /* OTG/Host PHY Tuning Code */
#elif defined(XXXX)
    ...
}
```

### 3.3 RK2116 USB2.0 PHY {#33-rk2116-usb20-phy}

Ajouter le code de réglage RK2116 USB2.0 dans `HAL_USB_HsPhyInit()` dans `bsp/rockchip/common/hal/lib/hal/src/hal_usb_phy.c`.

```text
HAL_Status HAL_USB_HsPhyInit(uint8_t id)
{
    ...
#elif defined(RKMCU_RK2116)
    /* OTG PHY Tuning Code */
#elif defined(XXXX)
    ...
}
```

### 3.4 RK2118 USB2.0 PHY {#34-rk2118-usb20-phy}

Ajouter le code de réglage RK2118 USB2.0 dans `HAL_USB_HsPhyInit()` dans `bsp/rockchip/common/hal/lib/hal/src/hal_usb_phy.c`.

```text
HAL_Status HAL_USB_HsPhyInit(uint8_t id)
{
    ...
#elif defined(RKMCU_RK2118)
    /* OTG PHY Tuning Code */
#elif defined(XXXX)
    ...
}
```

### 3.5 RK3036/RK312X USB2.0 PHY {#35-rk3036rk312x-usb20-phy}

RK3036 prend actuellement en charge uniquement le noyau 3.10. Ajouter le code à `usb20otg_hw_init()` dans `kernel/drivers/usb/dwc_otg_310/usbdev_rk3036.c`.

```text
static void usb20otg_hw_init(void) {
    .../* OTG/Host PHY Tuning Code */
}
```

Ajouter le code de réglage RK312X dans `rk312x_usb2phy_tuning()` dans `kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`.

```text
static int rk312x_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* OTG/Host PHY Tuning Code */
}
```

### 3.6 RK3228 USB2.0 PHY {#36-rk3228-usb20-phy}

Ajouter le code de réglage RK3228 dans `rk3228_usb2phy_tuning()` dans `kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`.

```text
static int rk3228_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* OTG/Host PHY Tuning Code */
}
```

### 3,7 RK3288 USB2.0 PHY {#37-rk3288-usb20-phy}

RK3288 possède deux versions de pilote PHY. Sélectionnez Kernel Version 4.4 pour le noyau 4.4 et plus ancien, ou 4.19 pour le noyau 4.19 et plus récent. Cela n'affecte que le format de code généré, et non les commandes io. Pour le 4.19, ajouter le réglage à `rk3288_usb_phy_probe_init()` dans `kernel/drivers/phy/rockchip/phy-rockchip-usb.c`. Trois ports USB nécessitent une condition de déconnectation avant chaque fragment de code converti. Code OTG:

```text
if (rk_phy->reg_offset == 0x320) {
    ... /* OTG PHY Tuning Code */
}
```

Code HOST1 :

```text
if (rk_phy->reg_offset == 0x334) {
    ... /* HOST1 PHY Tuning Code */
}
```

Code HOST2 :

```text
if (rk_phy->reg_offset == 0x348) {
    ... /* HOST2 PHY Tuning Code */
}
```

Le noyau RK3288 4.4 driver: `kernel/drivers/usb/dwc_otg_310/usbdev_rk32.c`. Ajouter le code OTG à `usb20otg_hw_init()`, HOST1 à `rk_ehci_hw_init()` et HOST2 à `usb20host_hw_init()`.

### 3.8 RK3308B_S/RK3308 USB2.0 PHY {#38-rk3308b_srk3308-usb20-phy}

Pour RK3308B_S, ajouter le code à la fin de la branche `soc_is_rk3308bs()` dans `rk3308_usb2phy_tuning()` dans `kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`.

```text
if (soc_is_rk3308bs()) {
    ... /* OTG/HOST PHY Tuning Code */
}
```

Pour RK3308, ajouter le code à l'autre branche dans `rk3308_usb2phy_tuning()` dans `kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`.

```text
if (soc_is_rk3308bs()) {
    ...
} else {
    .../* OTG/HOST PHY Tuning Code */
}
```

### 3.9 RK3326S/PX30S/RK3326/PX30/RK3328 USB2.0 PHY {#39-rk3326spx30srk3326px30rk3328-usb20-phy}

Pour RK3326S/PX30S, ajouter le code à la branche `soc_is_px30s()` de `rk3328_usb2phy_tuning()` dans `kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`.

```text
if (soc_is_px30s()) {
    .../* OTG/HOST PHY Tuning Code */
}
```

Pour RK3326/PX30/RK3328, ajouter le code à l'autre branche de `rk3328_usb2phy_tuning()` dans `kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`.

```text
if (soc_is_px30s()) {
    ...
} else {
    .../* OTG/HOST PHY Tuning Code */
}
```

### 3.10 RK3399 USB2.0 PHY {#310-rk3399-usb20-phy}

Ajouter le réglage RK3399 USB2.0 avant `if (!of_property_read_bool(node, "rockchip,u2phy-tuning"))` dans `rk3399_usb2phy_tuning()` dans `kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`. TYPE-C0/HOST0 partage le PHY à 0xe450; TYPE-C1/HOST1 partage 0xe460. Le préfixe a généré un code avec une condition d'adresse de registre pour distinguer ces quatre ports.

```text
if (rphy->phy_cfg->reg == 0xe450) {
    .../* TYPE-C0/HOST0 PHY Tuning Code */
} else {
    ... /* TYPE-C1/HOST1 PHY Tuning Code */
}
if (!of_property_read_bool(node, "rockchip,u2phy-tuning"))
    return ret;
```

### 3.11 RK3506 USB2.0 PHY {#311-rk3506-usb20-phy}

Ajouter le code de réglage RK3506 USB2.0 dans `rk3506_usb2phy_tuning()` dans `kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`.

```text
static int rk3506_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* USB2.0 PHY Tuning Code */
}
```

### 3.12 RK3528 USB2.0 PHY {#312-rk3528-usb20-phy}

Ajouter le code de réglage RK3528 USB2.0 dans `rk3528_usb2phy_tuning()` dans `kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`.

```text
static int rk3528_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* USB2.0 PHY Tuning Code */
}
```

### 3.13 RK3562 USB2.0 PHY {#313-rk3562-usb20-phy}

Ajouter le code de réglage RK3562 USB2.0 dans `rk3562_usb2phy_tuning()` dans `kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`.

```text
static int rk3562_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* USB2.0 PHY Tuning Code */
]
```

### 3.14 RK3568/RK3566 USB2.0 PHY {#314-rk3568rk3566-usb20-phy}

Code de partage RK3568/RK3566 annexé à `rk3568_usb2phy_tuning()` dans `kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`. RK3568 OTG/HOST1 share base 0xfe8a0000; HOST2/HOST3 share 0xfe8b0000. Utilisez une condition d'adresse de base avant le code généré. OTG/HOST1:

```text
if (rphy->phy_cfg->reg == 0xfe8a0000) {
    ... /* OTG/Host1 PHY Tuning Code */
}
```

Code HOST2/HOST3:

```text
if (rphy->phy_cfg->reg == 0xfe8b0000) {
    ... /* Host2/Host3 PHY Tuning Code */
}
```

### 3.15 RK3576 USB2.0 PHY {#315-rk3576-usb20-phy}

Ajouter le réglage RK3576 USB2.0 dans `rk3576_usb2phy_tuning()` dans `kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`. Ses deux ports OTG0/OTG1 se distinguent par `rphy->phy_cfg->reg`, comme le montre :

```text
static int rk3576_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
        unsigned int reg;
        int ret = 0;

        if (rphy->phy_cfg->reg == 0x0) {
            .../* OTG0 PHY Tuning Code */
        } else if (rphy->phy_cfg->reg == 0x2000) {
            .../* OTG1 PHY Tuning Code */
        }
        return ret;
}
```

### 3.16 RK3588 USB2.0 PHY {#316-rk3588-usb20-phy}

Ajouter le réglage RK3588 USB2.0 dans `rk3588_usb2phy_tuning()` dans `kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`. Distinction des types-C0,-C1, HOST0 et HOST1 par `rphy->phy_cfg->reg`:

```text
if (rphy->phy_cfg->reg == 0x0000) {
    .../* TYPE-C0 PHY Tuning Code */
} else if (rphy->phy_cfg->reg == 0x4000) {
    .../* TYPE-C1 PHY Tuning Code */
} else if (rphy->phy_cfg->reg == 0x8000) {
    .../* HOST0 PHY Tuning Code */
} else if (rphy->phy_cfg->reg == 0xc000) {
    .../* HOST1 PHY Tuning Code */
}
```

### 3.17 RV1103/RV1106 USB2.0 PHY {#317-rv1103rv1106-usb20-phy}

Ajouter le code de réglage RV1103/RV1106 dans `rv1106_usb2phy_tuning()` dans `kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`.

```text
static int rv1106_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* OTG PHY Tuning Code */
}
```

### 3.18 RV1103B USB2.0 PHY {#318-rv1103b-usb20-phy}

Ajouter le code de réglage RV1103B dans `rv1103b_usb2phy_tuning()` dans `kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`.

```text
static int rv1103b_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* OTG PHY Tuning Code */
}
```

### 3.19 RV1109/RV1126 USB2.0 PHY {#319-rv1109rv1126-usb20-phy}

Ajouter le code de réglage RV1109/RV1126 dans `rv1126_usb2phy_tuning()` dans `kernel/drivers/phy/rockchip/phy-rockchip-naneng-usb2.c`.

```text
static int rv1126_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    if (rphy->phy_cfg->reg == 0xff4c0000) {
        .../* OTG PHY Tuning Code */
    }
    if (rphy->phy_cfg->reg == 0xff4c8000) {
        .../* HOST PHY Tuning Code */
    }
}
```

### 3.20 RV1126B/RV1126B-P USB2.0 PHY {#320-rv1126brv1126b-p-usb20-phy}

Ajouter le code de réglage RV1126B/RV1126B-P dans `rv1126b_usb2phy_tuning()` dans `kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`.

```text
static int rv1126b_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* OTG/HOST PHY Tuning Code */
}
```

### 3.21 RK1808 USB3.1 PHY {#321-rk1808-usb31-phy}

Ajouter le code de réglage RK1808 USB3.1 dans `rk1808_combphy_cfg` dans `kernel/drivers/phy/rockchip/phy-rockchip-inno-combphy.c`.

```text
static int rk1808_combphy_cfg(struct rockchip_combphy_priv *priv)
{
    ...
    if (priv->phy_type == PHY_TYPE_PCIE) {
        ...
    } else if (priv->phy_type == PHY_TYPE_USB3) {
        ...
        /*
         * Tuning Tx:
         * offset 0x21b8 bit[7:4]: lane 0 TX driver swing
         * tuning bits with weight, "1111" represents the
         * largest swing and "0000" the smallest.
         */
        reg = readl(priv->mmio + 0x21b8);
        reg = (reg & ~0xf0) | 0xe0;
        writel(reg, priv->mmio + 0x21b8);

        .../* USB3.1 PHY Tuning Code */

        ...
    } else {
        dev_err(priv->dev, "failed to cfg incompatible PHY type\n");
        return -EINVAL;
    }
    return 0;
}
```

### 3.22 RK1820 USB3.1 PHY {#322-rk1820-usb31-phy}

Ajouter le code de réglage RK1820 USB3.1 dans `HAL_USB_SsPhyInit()` dans `bsp/rockchip/common/hal/lib/hal/src/hal_usb_phy.c`.

```text
HAL_Status HAL_USB_SsPhyInit(uint8_t id)
{
    ...
    switch (id) {
    case 0:
#ifdef COMB_PIPE_PHY0_BASE
    /* OTG PHY Tuning Code */
#endif
        break;
    case 1:
#ifdef COMB_PIPE_PHY1_BASE
    /* OTG PHY Tuning Code */
#endif
        break;
    default:
        break;
    }
    ...
}
```

### 3.23 RK3399 USB3.1 PHY {#323-rk3399-usb31-phy}

Ajouter le code de réglage RK3399 USB3.1 dans `tcphy_tx_usb3_cfg_lane()` dans `kernel/drivers/phy/phy-rockchip-typec.c`.

```text
static void tcphy_tx_usb3_cfg_lane(struct rockchip_typec_phy *tcphy, u32 lane)
{
    .../* OTG0/OTG1 PHY Tuning Code */
}
```

### 3.24 RK3528/RK3562/RK3566/RK3568 USB3.1 PHY {#324-rk3528rk3562rk3566rk3568-usb31-phy}

Le code RK3528, RK3562 et RK3568 USB3.1 appartient à la fonction combphy_cfg correspondante dans `kernel/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c`. Le point d'insertion RK3528 dans `rk3528_combphy_cfg` est le suivant:

```text
case PHY_TYPE_USB3:
    ...
    /* Enable adaptive CTLE for USB3.0 Rx */
    val = readl(priv->mmio + 0x200);
    val &= ~GENMASK(17, 17);
    val |= 0x01;
    writel(val, priv->mmio + 0x200);
    ...
    .../* USB3.1 PHY Tuning Code */
    ...
    param_write(priv->phy_grf, &cfg->pipe_txcomp_sel, false);
    param_write(priv->phy_grf, &cfg->pipe_txelec_sel, false);
    param_write(priv->phy_grf, &cfg->usb_mode_set, true);
    break;
```

Point d'insertion RK3562 dans `rk3562_combphy_cfg`:

```text
case PHY_TYPE_USB3:
    /* Set SSC downward spread spectrum */
    val = readl(priv->mmio + (0x1f << 2));
    val &= ~GENMASK(5, 4);
    val |= 0x01 << 4;
    writel(val, priv->mmio + 0x7c);
    ...
    .../* USB3.1 PHY Tuning Code */
    ...
    param_write(priv->phy_grf, &cfg->pipe_sel_usb, true);
    param_write(priv->phy_grf, &cfg->pipe_txcomp_sel, false);
    param_write(priv->phy_grf, &cfg->pipe_txelec_sel, false);
    param_write(priv->phy_grf, &cfg->usb_mode_set, true);
    break;
```

Code de partage RK3566 et RK3568; insérez-le à ce point dans `rk3568_combphy_cfg`:

```text
case PHY_TYPE_USB3:
    ...
    /* Set PLL KVCO to min and set PLL charge pump current to max */
    writel(0xf0, priv->mmio + (0xa << 2));
    ...
    .../* USB3.1 PHY Tuning Code */
    ...
    param_write(priv->phy_grf, &cfg->pipe_sel_usb, true);
    param_write(priv->phy_grf, &cfg->pipe_txcomp_sel, false);
    param_write(priv->phy_grf, &cfg->pipe_txelec_sel, false);
    param_write(priv->phy_grf, &cfg->usb_mode_set, true);
```

### 3.25 RK3576 USB3.1 PHY {#325-rk3576-usb31-phy}

Ajouter RK3576 USB3-OTG0 à `udphy_init()` dans `kernel/drivers/phy/rockchip/phy-rockchip-usbdp.c`.

```text
ret = udphy_status_check(udphy);
if (ret)
    goto assert_phy;
    .../* USB3-OTG0 PHY Tuning Code */
return 0;
```

Ajouter RK3576 USB3-OTG1 à `rk3576_combphy_cfg()` dans `kernel/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c`.

```text
case PHY_TYPE_USB3:
    /* Set Rx squelch input filler bandwidth */
    writel(0x0d, priv->mmio + (0x14 << 2));
    ...
    .../* USB3-OTG1 PHY Tuning Code */
    ...
    param_write(priv->phy_grf, &cfg->pipe_txcomp_sel, false);
    param_write(priv->phy_grf, &cfg->pipe_txelec_sel, false);
    param_write(priv->phy_grf, &cfg->usb_mode_set, true);
    break;
```

### 3.26 RK3588 USB3.1 PHY {#326-rk3588-usb31-phy}

RK3588 USB3-OTG et USB3-HOST utilisent différents points d'insertion. USB3-OTG n'a actuellement pas d'interface de réglage dédiée comme USB2.0, donc ajoutez son code à `rk3588_udphy_init()` dans `kernel/drivers/phy/rockchip/phy-rockchip-usbdp.c`.

```text
ret = rk3588_udphy_status_check(udphy);
if (ret)
    goto assert_phy;
    .../* USB3-OTG PHY Tuning Code */
return 0;
```

Le réglage RK3588 USB3-HOST appartient à `rk3588_combphy_cfg()` dans `kernel/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c`.

```text
case PHY_TYPE_USB3:
    /* Set SSC downward spread spectrum */
    val = readl(priv->mmio + (0x1f << 2));
    val &= ~GENMASK(5, 4);
    val |= 0x01 << 4;
    ...
    .../* USB3-HOST PHY Tuning Code */
    ...
    param_write(priv->phy_grf, &cfg->pipe_txcomp_sel, false);
    param_write(priv->phy_grf, &cfg->pipe_txelec_sel, false);
    param_write(priv->phy_grf, &cfg->usb_mode_set, true);
    break;
```

### 3.27 RV1126B USB3.1 PHY {#327-rv1126b-usb31-phy}

Ajouter le code de réglage RV1126B USB3.1 dans `rv1126b_combphy_cfg()` dans `kernel/drivers/phy/rockchip/phy-rockchip-naneng-combphy.c`.

```text
case PHY_TYPE_USB3:
    /* Set Rx squelch input filler bandwidth */
    writel(0x0e, priv->mmio + (0x14 << 2));
    ...
    .../* USB3.1 PHY Tuning Code */
    ...
    rockchip_combphy_param_write(priv->phy_grf, &cfg->pipe_sel_usb, true);
    rockchip_combphy_param_write(priv->phy_grf, &cfg->pipe_txcomp_sel, false);
    rockchip_combphy_param_write(priv->phy_grf, &cfg->pipe_txelec_sel, false);
    rockchip_combphy_param_write(priv->phy_grf, &cfg->usb_mode_set, true);
    break;
```

{% endraw %}
