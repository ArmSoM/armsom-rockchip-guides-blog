---
title: 'Outil SQ USB 1.5: du diagnostic de la bande oculaire USB aux paramètres PHY'
description: USB SQ Tool génère des commandes de test spécifiques à la plate-forme, des paramètres d'enregistrement et un code PHY-driver de référence.
excerpt: USB SQ Tool génère des commandes de test spécifiques à la plate-forme, des paramètres d'enregistrement et un code PHY-driver de référence.
translation_key: rockchip-tool-usb-sq-tool
slug: rockchip-tool-usb-sq-tool
lang: fr
date: '2026-11-15'
author: ArmSoM
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- Outil USB SQ
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![Outil USB SQ](/assets/rockchip-tools/flows/usb-sq-tool-en.svg)

## Référence technique complète de l'outil USB SQ V1.4.0 {#complete-usb-sq-tool-v140-technical-reference}

Cette section suit le manuel V1.4.0 groupé. Les sections techniques correspondantes réutilisent nos traductions V1.8.0 relead, filtrées à l'ancienne portée; les listes de plateformes plus récentes n'établissent pas de support dans un outil plus ancien. La liste principale de USB2.0 contient RK3588/RK3588S, RK3568/RK3566/RK3562/RK3528, RK3399, PX30/PX30S, RK3308/RK3308B-S, RK3326/RK3326S, RK3228, RK3288, RK3328 et RV1103/RV1106. RK3328 couvre OTG/HOST mais exclut USB3 U2PHY. USB3.1 liste les RK3528/RK3562/RK3566/RK3568/RK3588. Les sections sources ultérieures discutent également de RK3036/RK312X et RV1109/RV1126, une divergence conservée ici. Suivez la séquence d'interface Windows : plate-forme, port, commande de test, paramètres, confirmation et sortie de code. Améliorer d'abord le câble, l'impédance et la puissance, puis s'aligner progressivement sur un diagramme oculaire; les valeurs plus grandes ne sont pas intrinsèquement meilleures.

L'exemple source RK3562 se termine par `]`; il est conservé et n'est pas directement compilable. Toutes les ellipses sont des esquisses en insert, pas des patchs complets. Tous les chiffres sont les chiffres originaux de V1.4.0 chinois.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/0ec9ef065fdc/p04-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/0ec9ef065fdc/p04-f01.webp" alt="Sélectionnez la plateforme USB et le type PHY" width="744" height="747" style="width:100%;max-width:744px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 1: Sélectionnez la plateforme USB et le type PHY</strong></figcaption>
</figure>

### 1. RK3399 USB2.0 Interface de réglage {#1-rk3399-usb20-tuning-interface}

RK3399 USB2.0 supporte TYPE-C0, TYPE-C1, HOST0 et HOST1. Étapes d'alignement:

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/0ec9ef065fdc/p05-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/0ec9ef065fdc/p05-f01.webp" alt="Interface de réglage PHY RK3399 USB2.0" width="984" height="1002" style="width:100%;max-width:984px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 2: Interface de réglage des PHY RK3399 USB2.0</strong></figcaption>
</figure>

1. Sélectionnez l'interface de test à gauche de la case rouge 1 ; le champ droit génère automatiquement sa commande de test SQ.

2. Sélectionnez les paramètres dans la case rouge 2. Pré-accentuation est sélectionnée à l'aide de cases à cocher; d'autres éléments utilisent des contrôles comme la case 4, acceptant des valeurs dactylographiées ou des boutons haut/bas. Chaque article indique sa gamme et sa description valides.

3. Choisissez les paramètres et appuyez sur Confirmer dans la case rouge 3. Le champ adjacent génère des commandes io, et le code Output dans la case 5 génère du code de référence.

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

### 2. RK3568 USB2.0 Interface de réglage {#2-rk3568-usb20-tuning-interface}

RK3568 USB2.0 prend en charge les systèmes OTG, HOST1, HOST2 et HOST3. Étapes d'alignement:

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/0ec9ef065fdc/p07-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/0ec9ef065fdc/p07-f01.webp" alt="RK3568 USB2.0 Paramètres PHY et sortie de code" width="984" height="1025" style="width:100%;max-width:984px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 3: Paramètres de PHY et sortie de code RK3568 USB2.0</strong></figcaption>
</figure>

1. Sélectionnez l'interface de test à gauche de la case rouge 1 ; le champ droit génère automatiquement sa commande de test SQ.

2. Les registres RK3568 USB2.0 PHY ne sont pas dotés de bits write_enable de 16 bits supérieurs. Pour éviter de changer des bits non liés ou non adaptés, lisez la valeur initiale du registre en utilisant la commande dans la case rouge 2 et entrez-la dans le champ de valeur initiale à sa droite.

3. Sélectionnez les paramètres dans la case rouge 3. Pré-accentuation utilise des cases à cocher; d'autres articles utilisent des contrôles comme la case 5, avec des boutons d'entrée manuelle ou vers le haut/vers le bas. Chaque article fournit la gamme et la description.

4. Appuyez sur Confirmer dans la case rouge 4. Le champ adjacent génère des commandes io et Code Output dans la case 6 génère du code de référence. Important : le champ valeur initiale contient des valeurs par défaut. Si ces valeurs par défaut ne sont pas remplacées manuellement, elles peuvent affecter le réglage. Lisez toujours la valeur courante du registre et entrez-la avant de tester.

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

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/0ec9ef065fdc/p09-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/0ec9ef065fdc/p09-f01.webp" alt="Option de pré-accentuation des POE" width="984" height="381" style="width:100%;max-width:984px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 4: Option de pré-accentuation des POE</strong></figcaption>
</figure>

1. Activer la pré-accentuation EOP, désactivée par défaut dans le SDK, comme le montre la figure 4.

2. Réduire le seuil de déconnexion de l'hôte. Certaines puces Rockchip n'ont pas de réglage EOP : sautez l'étape 1 selon l'interface d'outil actuelle. Sinon, effectuer l'étape 2 en plus de l'étape 1 seulement si l'étape 1 ne donne aucune amélioration claire. Une réduction excessive du seuil peut provoquer des déconnexions spontanées pendant l'utilisation normale; évaluer ce risque.

2) Déconnection inattendue de USB2.0 pendant le fonctionnement normal : essayez d'augmenter le seuil de déconnexion de l'hôte. Chaque déconnexion n'est pas liée au seuil; les défauts ou les conditions matérielles des appareils sont souvent responsables, alors ne pas s'aligner aveuglément. La pré-accentuation de l'EOP est déjà désactivée par défaut dans le SDK; aucune écriture supplémentaire invalidante n'est nécessaire. Des augmentations excessives des seuils peuvent empêcher la détection de débranchement.

RK356X Le réglage B_Sessionvalid s'adresse à un PC qui ne reconnaît pas un périphérique USB (ADB/MTP) ou qui le perd après détection. Essayez d'abaisser le seuil de décision de tension : par défaut 3'b000; les paramètres de source recommandés sont 3'b111 (7) ou 3'b101 (5).

Trois principales causes matérielles de défaillance de connexion de l'appareil: faible VBUS (en dessous de 4.7V cause généralement des problèmes); ondulation excessive USB_AVDD1V0 ou le relèvement à 1.2V, empêchant une détection valide Bvalid; ondulation excessive de tension logique, perturbant le contrôleur.

### 3. RK3588 USB2.0 Interface de réglage {#3-rk3588-usb20-tuning-interface}

RK3588 USB2.0 supporte TYPE-C0, TYPE-C1, USB2.0 HOST0 et USB2.0 HOST1. Étapes :

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/0ec9ef065fdc/p10-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/0ec9ef065fdc/p10-f01.webp" alt="Interface de réglage PHY RK3588 USB2.0" width="984" height="828" style="width:100%;max-width:984px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 5: Interface de réglage PHY RK3588 USB2.0</strong></figcaption>
</figure>

1. Sélectionnez l'interface de test à gauche de la case rouge 1 ; le champ droit génère automatiquement sa commande de test SQ.

2. Sélectionnez les paramètres dans la case rouge 2 en tapant ou en utilisant des boutons haut/bas. Chaque article indique sa portée et sa description.

3. Choisissez les paramètres et appuyez sur Confirmer dans la case rouge 2. Le champ adjacent génère des commandes io, et le code Output dans la case 3 génère du code de référence.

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

### 4. RK3588 USB3.1 Interface de réglage {#4-rk3588-usb31-tuning-interface}

RK3588 USB3.1 couvre le réglage USB3-OTG0 (USB3&amp;Dp CombPhy0), USB3-OTG1 (USB3&amp;Dp CombPhy1) et USB3-HOST2 (USB3&amp;PCIE&amp;SATA CombPhy). Étapes :

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/0ec9ef065fdc/p12-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/0ec9ef065fdc/p12-f01.webp" alt="RK3588 USB3.1 ports et paramètres PHY" width="984" height="1041" style="width:100%;max-width:984px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 6: ports et paramètres PHY RK3588 USB3.1</strong></figcaption>
</figure>

1. Sélectionnez l'interface de test à gauche de la case rouge 1 ; le champ droit génère automatiquement sa commande de test SQ.

2. Pour USB3-OTG0/1, lisez d'abord le registre d'orientation de CombPhy0/1 en utilisant la case 2, puis entrez sa valeur. Il doit correspondre à 0xCx ou 0x3x, sinon une erreur apparaît. Si la lecture échoue (habituellement avec le type C), attachez un câble USB au port sous test, donc CombPhy0/1 est actif, puis relisez.

3. Pour USB3-HOST2 case 2 et appuyez sur START dans la case 3.

4. Après START, USB3-OTG0/1 active les boutons Confirmer côté gauche dans la case 5 et désactive les boutons USB3-HOST2 côté droit dans la case 6; la sélection HOST2 inverse cela.

5. RK3588 USB3.1 Les registres PHY ne sont pas dotés de bits write_enable de 16 bits supérieurs. Pour éviter de modifier des bits non liés ou non adaptés, lisez la valeur initiale du registre en utilisant la commande dans la case rouge 4 et entrez-la dans le champ de valeur initiale à sa droite.

6. Choisissez les paramètres et appuyez sur Confirmer dans la case rouge 5. Le champ adjacent génère des commandes io, et le code Output dans la case 7 génère du code de référence.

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

### 5. RV1106 USB2.0 Interface de réglage {#5-rv1106-usb20-tuning-interface}

RV1106 USB2.0 supporte la pré-emphase, sa résistance, ODT, hauteur des yeux, squuelch, Bvalid et seuils de déconnexion. RV1103 et RV1103B ne possèdent pas de broche de paquet VBUS DET et ne peuvent donc pas régler Bvalid ; d'autres options correspondent à RV1106.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/0ec9ef065fdc/p14-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/0ec9ef065fdc/p14-f01.webp" alt="Interface de réglage PHY RV1106 USB2.0" width="984" height="960" style="width:100%;max-width:984px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 7: Interface de réglage PHY RV1106 USB2.0</strong></figcaption>
</figure>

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

### 6. RV1109 USB2.0 Interface de réglage {#6-rv1109-usb20-tuning-interface}

RV1109 USB2.0 supporte la vitesse de déplacement, la hauteur des yeux, le squuelch et le seuil de déconnexion. RV1126 a les mêmes options.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/0ec9ef065fdc/p15-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/0ec9ef065fdc/p15-f01.webp" alt="Interface de réglage PHY RV1109 USB2.0" width="984" height="666" style="width:100%;max-width:984px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 8: Interface de réglage PHY RV1109 USB2.0</strong></figcaption>
</figure>

Tableau 7. Paramètres de réglage du signal RV1109 USB2.0

| Paramètre | Descriptif |
| --- | --- |
| Taux de gluttage | Ajuster la vitesse de l'œil de Tx HS |
| Hauteur des yeux | Régler la hauteur des yeux HS Tx |
| Équeil | Ajuster le seuil de la HS Rx scuuelch |
| Déconnecter la détection HOST | Régler le seuil de déconnexion; HOST seulement |

### 7. RK3528 USB3.1 Interface de réglage {#7-rk3528-usb31-tuning-interface}

RK3528 USB3.1 prend en charge le Txswing complet et le Txmargin, le Low Swing et le Txmargin, le De-emphasis Tx et le niveau Boost. RK3562 et RK3568 partagent ces options.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/0ec9ef065fdc/p16-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/0ec9ef065fdc/p16-f01.webp" alt="Interface de réglage PHY RK3528 USB3.1" width="984" height="687" style="width:100%;max-width:984px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 9: Interface de réglage PHY RK3528 USB3.1</strong></figcaption>
</figure>

Tableau 10. Paramètres de réglage du signal RK3528 USB3.1

| Paramètre | Descriptif |
| --- | --- |
| Txswing complet et TXmargin | Réglage complet de la swing/de la txmargine: TX_SWING et TX_MARGIN[2:0] contrôlent conjointement l'amplitude de sortie Tx |
| Bas balançoire et Txmargin | Bas swing/Txmargin tuning; même fonction que Full Tx swing, différents niveaux |
| TX Dé-accentuation | Configurer le niveau de désemphase de l'émetteur |
| Niveau de rappel | Régler le niveau de boost Tx |

### 8. RK3036/RK312X USB2.0 PHY {#8-rk3036rk312x-usb20-phy}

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

### 9. RK3228 USB2.0 PHY {#9-rk3228-usb20-phy}

Ajouter le code de réglage RK3228 dans `rk3228_usb2phy_tuning()` dans `kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`.

```text
static int rk3228_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* OTG/Host PHY Tuning Code */
}
```

### 10. RK3288 USB2.0 PHY {#10-rk3288-usb20-phy}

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

### 11. RK3308B_S/RK3308 USB2.0 PHY {#11-rk3308b_srk3308-usb20-phy}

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

### 12. Le Conseil de sécurité RK3326S/PX30S/RK3326/PX30/RK3328 USB2.0 PHY {#12-rk3326spx30srk3326px30rk3328-usb20-phy}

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

### 13. RK3399 USB2.0 PHY {#13-rk3399-usb20-phy}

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

### 14. RK3528 USB2.0 PHY {#14-rk3528-usb20-phy}

Ajouter le code de réglage RK3528 USB2.0 dans `rk3528_usb2phy_tuning()` dans `kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`.

```text
static int rk3528_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* USB2.0 PHY Tuning Code */
}
```

### 15. RK3562 USB2.0 PHY {#15-rk3562-usb20-phy}

Ajouter le code de réglage RK3562 USB2.0 dans `rk3562_usb2phy_tuning()` dans `kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`.

```text
static int rk3562_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* USB2.0 PHY Tuning Code */
]
```

### 16. RK3568/RK3566 USB2.0 PHY {#16-rk3568rk3566-usb20-phy}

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

### 17. RK3528/RK3562/RK3566/RK3568 USB3.1 PHY {#17-rk3528rk3562rk3566rk3568-usb31-phy}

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

### 18. RK3588 USB2.0 PHY {#18-rk3588-usb20-phy}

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

### 19. RK3588 USB3.1 PHY {#19-rk3588-usb31-phy}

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

### 20. RV1103/RV1106 USB2.0 PHY {#20-rv1103rv1106-usb20-phy}

Ajouter le code de réglage RV1103/RV1106 dans `rv1106_usb2phy_tuning()` dans `kernel/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`.

```text
static int rv1106_usb2phy_tuning(struct rockchip_usb2phy *rphy)
{
    .../* OTG PHY Tuning Code */
}
```

### 21. Les États-Unis d'Amérique RV1109/RV1126 USB2.0 PHY {#21-rv1109rv1126-usb20-phy}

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

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Documents et chiffres de sources {#source-documents-and-figures}

- Rockchip_Introduction_USB_SQ_Tool_CN_V1.4.0.pdf

## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [Outil de QS USB pour puces de roche : USB2.0/USB3.1 Intégration de code et d'accord PHY](/fr/articles/165-rockchip-usb-sq-tool/)
- [PinDebug: inspect Rockchip IOMUX, GPIO et domaines de tension](/fr/articles/rockchip-tool-pin-debug/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
