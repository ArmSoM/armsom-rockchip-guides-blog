---
title: Rockchip RK860 Fiche technique de la régulateur et référence de registre
description: Rockchip RK860 Fiche technique de la réglementation et référence du registre — Rev 1.6
excerpt: Rockchip RK860 Fiche technique de la régulateur et référence de registre
translation_key: 220-rockchip-rk860-datasheet
slug: 220-rockchip-rk860-datasheet
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: hardware
products: []
tags:
- ArmSoM
- Rockchip
- RK860
- PMIC
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RK860 fiche technique: régulateur, registres et conception thermique

Référence de la plateforme ArmSoM. Il s'agit de la fiche de données RK860 puce, pas d'une déclaration que chaque ArmSoM board utilise ce périphérique. Confirmez la variante exacte RK860-0/1/2/3, schéma de tableau, topologie de puissance, adresse I2C et pilote BSP avant de l'appliquer. Aucune version particulière de SoC, SDK/BSP ou noyau n'est spécifiée par cette fiche technique. Les courbes de performance de la source sont des exemples du fabricant, et non des mesures ArmSoM; aucune vérification matérielle n'a été effectuée.

Source: `Rockchip_RK860_Datasheet_V1.6-20221117.pdf`, Rev 1.6, 20 pages PDF. Seule une source anglaise a été fournie. Les quatre éditions utilisent donc les chiffres anglais originaux; il n'y a pas de chiffres chinois. L'organisme technique est le chapitre 1-7 (PDF pages 6-20). Les incohérences de la source énumérées à la fin demeurent explicitement visibles.

## 1. Présentation {#1-introduction}

### 1.1 Aperçu {#11-overview}

RK860 est un régulateur continu/DC synchrone à haute efficacité 2.4MHz capable de fonctionner jusqu'à 7A sur une plage d'entrée 2.7V–5.5V. Ses interrupteurs principaux et synchrones ont tous deux un faible RDS(ON) pour minimiser les pertes de conduction. I2C programme la sortie de 0.7125V à 1.5V en étapes 12.5mV, ou de 0.5V à 1.5V en étapes 6.25mV. Il utilise un paquet WLCSP 1.65mm × 2.05mm-20 qui permet d'économiser de l'espace.

### 1.2 Caractéristiques {#12-features}

- Entrée : 2.7V–5.5V.
- La fréquence de commutation 2.4MHz réduit les composants externes.
- Courant de quiescent typique : 70uA à VIN=3.8V, Temp=25°C.
- Résistance interne PFET/NFET: liste des caractéristiques source dit **24mohm/16ohm @ VIN=3.8V**; la table électrique donne plutôt 24m- Ne pas résoudre ce conflit par hypothèse.
- Sortie programmable: 0.7125V–1.5V / 12.5mV par étape, ou 0.5V–1.5V / 6.25mV par étape.
- 7A capacité de sortie continue.
- Supporte un inducteur 0,24uH et des condensateurs de sortie céramique 22uF × 2.
- Protection contre les hiccups pour un court-circuit dur.
- Cycle intégré par cycle OCP et VIN-OVP/UVLO/DIE-TSD.
- RoHS conforme et sans halogène.
- Emballage compact WLCSP 1,65 × 2,05-20.

### 1.3 Diagrammes d'application types {#13-typical-application-diagrams}

![Graphique 1-1. Demande générale (original anglais).](/docs/rockchip-rk860-datasheet/images/p06-general.webp)

Graphique 1-1. Demande générale (original anglais).

![Graphique 1-2. Application spéciale avec C1≥1uF, AP/CAP et le routage PCB (original anglais).](/docs/rockchip-rk860-datasheet/images/p07-special.webp)

Graphique 1-2. Application spéciale avec C1≥1uF, AP/CAP et le routage PCB (original anglais).

### 1.4 Affectation des épingles {#14-pin-assignment}

![Graphique 1-3. Affectation de l'épingle, vue en haut (original anglais).](/docs/rockchip-rk860-datasheet/images/p07-pins.webp)

Graphique 1-3. Affectation de l'épingle, vue en haut (original anglais).

### 1.5 Ordre du nombre d'épingles {#15-pin-number-order}

| Numéro | Nom | Fonction | I/O |
| --- | --- | --- | --- |
| D1,D2,E1,E2 | VIN | Puissance. Découpler au sol au moins deux condensateurs à filtre d'entrée céramique 10uF, placés le plus près possible entre le VIN et le GND. | Puissance |
| D3,D4,E3,E4 | LX | Noeud de commutation; se connecter au noeud de commutation de l'inducteur. | Sortie |
| B2,B3,C1,C2,C3,C4 | GND | C'est un terrain de puissance. | Sol |
| B4 | AGND | Un terrain analogique. |  |
| A1 | VSEL | Faible: VOUT est réglé par VSEL0. Haut : VOUT est réglé par VSEL1. | Entrée |
| A2 | EN | Activer le contrôle, actif haut. Ne laissez pas flotter. | Entrée |
| A3 | SCL | Horloge I2C. | Entrée |
| B1 | SDA | I2C données bidirectionnelles, égout ouvert (type source: -Open darin). | I/O |
| A4 | VOUT | Sens de sortie; connectez-vous au condensateur de sortie. | Sortie |

## 2. Caractéristiques électriques {#2-electrical-characteristics}

Note 1: Le dépassement des valeurs maximales absolues peut endommager définitivement le dispositif. Il s'agit de cotes de contrainte seulement; le fonctionnement en dehors des spécifications de fonctionnement n'est pas implicite. Une exposition prolongée à des conditions maximales absolues peut affecter la fiabilité.

Note 2: L'opération en dehors des conditions d'exploitation recommandées n'est pas garantie.

### 2.1 Evaluations maximales absolues (Note 1) {#21-absolute-maximum-ratings-note-1}

| Paramètre | Valeur | Unité |
| --- | --- | --- |
| Tension de la broche VIN | 6.0 | V |
| Autres tensions des broches | VIN+0.6 | V |
| Dissipation continue de puissance PD @ TA=25°C, WCSP4*5-20 | 0.5 | W |
| Température de jonction TJ | -40~150 | °C |
| Température du plomb, brasage 10 sec, TSOLDER | 260 | °C |
| Température de stockage TS | -65~150 | °C |
| ESD HBM | 2000 | V |
| DODME | 1000 | V |

### 2.2 Conditions d'exploitation recommandées (Note 2) {#22-recommended-operating-conditions-note-2}

| Paramètre | Symbole | Valeur | Unité |
| --- | --- | --- | --- |
| Tension d'alimentation | VIN | 2.7~5.5 | V |
| Tension de sortie | VOUT | 0.5~1.5 | V |
| Inducteur | L | 0.22~0.47 | uH |
| Condensateur d'entrée | CIN | >10 | uF |
| Condensateur de sortie | COUT | 44~88 | uF |
| Température de jonction | Tj | -40~125 | °C |
| Température ambiante | Ta | -40~85 | °C |

### 2.3 Caractéristiques électriques {#23-electrical-characteristics}

Sauf indication contraire: circuit d'application typique, VIN=3.8V, VOUT=1.0V, L=0.24uH, COUT=22uF*2, TA=25°C. Les cellules vierges sont vierges dans la source; elles ne sont pas nulles.

| Paramètre | Symbole | État | Min. | Tapez | Max. | Unité |
| --- | --- | --- | --- | --- | --- | --- |
| Seuil VIN UVLO | VIN_UVLO | Vin en hausse |  | 2.55 | 2.65 | V |
| Hystérésis VIN UVLO | VIN_UVLO_HYS | Chute de vin |  | 150 |  | mV |
| Seuil VIN OVP | VIN_OV | Vin en hausse |  | 6 |  | V |
| VIN Hystérésis OVP | VIN_OV_HYS | Chute de vin |  | 200 |  | mV |
| Courant de quistation | Iq | Pas de commutation, vfb=105%Vref |  | 70 |  | uA |
| Arrêt courant | Écrit | EN=L |  | 0.1 |  | uA |
| Logiciel d'arrêt courant | Isd_soft | EN=H, BUCK_EN=L |  | 25 |  | uA |
| Temps de démarrage en douceur interne | Tss | Vout=1.0V, de BUCK_EN bord ascendant à Vout>92% |  | 260 |  | uS |
| Fréquence des oscillateurs | C'est vrai. | PWM / FPWM | 2.2 | 2.4 | 2.6 | MHz |
| Résistance au rejet | Disque | EN=L/BUCK_EN=0 |  | 150 |  | Ω |
| Seuil élevé d'entrée EN/VSEL | VIH |  | 1.1 |  |  | V |
| Niveau de production en EN/VSEL seuil faible (groupes de sources sous seuil élevé) | VIL |  |  |  | 0.4 | V |
| SDA/SCL seuil d'entrée élevé | VIH |  | 1.26 |  |  | V |
| SDA/SCL seuil d'entrée faible (groupes de sources sous seuil élevé) | VIL |  |  |  | 0.54 | V |
| Précision de la Vout, erreur de tension de sortie | VREG1 | PWM forcé, VOUT=1.0V | -0.6 |  | +0.6 | % |
| Précision de la Vout, erreur de tension de sortie | VREG2 | Auto PFM, VOUT=1.0V | -1.5 |  | 1.5 | % |
| RISQUES DE POSTE(ON) | (en milliers de dollars) | VIN → LX, VIN=3.8V |  | 24 |  | mΩ |
| NMOS RDS(ON) | RDS(ON)N | LX → GND, VIN=3.8V |  | 16 |  | mΩ |
| Courant maximal des PMOS | Je parle |  | 8.5 |  |  | A |
| Courant maximal du NMOS | La Commission a décidé de ne pas modifier le règlement (CE) no 798/2008. |  | 7.0 |  |  | A |
| Température d’arrêt thermique | TSD | Seuil montant |  | 150 |  | °C |
| Hystérésis de l’arrêt thermique | TSD_HYS |  |  | 25 |  | °C |

## 3. Les versions de puce {#3-chip-versions}

| DIE-ID | I2C-ADDR (7 bits) | Plage de Vout / V | Vout par défaut / V | ÉTAPE / mV | DIE_ID |
| --- | --- | --- | --- | --- | --- |
| RK860-0 | 40H | 0.7125-1.5 | 1.0 | 12.5 | 0X8 |
| RK860-1 | 41H | 0.7125-1.5 | 1.0 | 12.5 | 0X8 |
| RK860-2 | 42H | 0.5-1.5 | 0.8 | 6.25 | 0XA |
| RK860-3 | 43H | 0.5-1.5 | 0.8 | 6.25 | 0XA |

## 4. Description du registre {#4-register-description}

### VSEL0_A — 0x00 {#vsel0_a--0x00}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x1 | BUCK_EN0 : le logiciel suck active. 1: activez BUCK; 0: éteignez. L'EN externe éteindrea le régulateur; lorsque l'EN est élevé, BUCK_EN a priorité. |
| 6 | RW | 0x0 | MODE0: 0 permet auto-PFM à charge légère; 1 force PWM. |
| 5:0 | RW | 0x17 | NSEL0: 12.5mV/étape, seulement DIE_ID=0X8. 000000=0.7125V; 000001=0.7250V; 000010=0.7375V; ...... 01011=1.0000V; ...... 111111=1.5V; |

### VSEL1_A — 0x01 {#vsel1_a--0x01}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x1 | BUCK_EN1 : le logiciel suck active. 1: activez BUCK-LOOP; 0: éteignez. L'EN externe éteindrea le régulateur; lorsque l'EN est élevé, BUCK_EN a priorité. |
| 6 | RW | 0x0 | MODE1: 0 permet auto-PFM à charge légère; 1 force PWM. |
| 5:0 | RW | 0x17 | NSEL1: 12.5mV/étape, seulement DIE_ID=0X8. 000000=0.7125V; 000001=0.7250V; 000010=0.7375V; ...... 01011=1.0000V; ...... 111111=1.5V; |

### Control_Register — 0x02 {#control_register--0x02}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x1 | Sortie Décharge : 0 désactive la résistance de décharge ; 1 l'autorise. |
| 6:4 | RW | 0x0 | Vitesse de glissement: taux de transition de tension positive. 000 = 10mV/0.15us 001 = 10mV/0.3us 010 = 10mV/0.6us 011 = 10mV/1.2us 100 = 10mV/2.4us 101 = 10mV/4.8us 110 = 10mV/9.6us 111 = 10mV/19.2us |
| 3:0 | RW | 0x0 | Toujours en arrière 0. RESET: le réglage à 1 réinitialise tous les registres aux valeurs par défaut. La source n'identifie pas un seul bit RESET à l'intérieur de 3:0; vérifiez l'implémentation avant d'écrire. |

### ID1 Registre — 0x03 {#id1-register--0x03}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:5 | R | 0x4 | Code du fournisseur de Rockchip IC. |
| 4 | R | 0x0 | Réservé; lit toujours 0. |
| 3:0 | R | 0x8/0xA | DIE_ID: 0x8 signifie 0.7125V–1.5V à 12.5mV/étape; 0xA signifie 0.5V–1.5V à 6.25mV/étape. |

### ID2 Registre — 0x04 {#id2-register--0x04}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:4 | R | 0x0 | Réservé; lit toujours 0. |
| 3:0 | R | NA | NA |

### Registre PGOOD — 0x05 {#pgood-register--0x05}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | R | 0x0 | PGOOD: 1 signifie dollar activé et soft-start complet (Vout>92% de la configuration normale); 0 signifie un Vout anormal. |
| 6 | R | 0x0 | Arrêt thermique. 1 : Tdie>150°C; 0 : Tdie<125°C. |
| 5 | R | 0x0 | IOVP: état d'arrêt de la surtension d'entrée. 1 : VIN>6V; 0 : VIN<5.8V. |
| 4 | R | 0x0 | UVLO: verrouillage sous tension d'entrée. 1: VIN <2.4V; 0: VIN>2.55V. |
| 3:0 | R | 0x0 | Réservé. |

### VSEL0_B Registre — 0x06 {#vsel0_b-register--0x06}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | R/W | 0x30 | NSEL0 : sélectionné lorsque VSEL=L; seulement DIE_ID=0XA. 001 000 = 0.5V 10 000 001 = 0.50625V 10 000 010 = 0.51250V ...... 0,110,000 = 0.8V ...... 10 100 000 = 1.5V &gt;10 100 000 = 1.5V |

### VSEL1_B Registre — 0x07 {#vsel1_b-register--0x07}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | R/W | 0x30 | NSEL1 : sélectionné lorsque VSEL=H; seulement DIE_ID=0XA. 001 000 = 0.5V 10 000 001 = 0.50625V 10 000 010 = 0.51250V ...... 0,110,000 = 0.8V ...... 10 100 000 = 1.5V &gt;10 100 000 = 1.5V |

## 5. Caractéristiques de performance typiques {#5-typical-performance-characteristics}

Toutes les courbes ci-dessous sont des exemples de sources, et non des mesures ArmSoM. Préserver leurs conditions d'exploitation lors de leur interprétation.

![Efficacité par rapport au courant de charge : Vin=3.3V, 4.2V, 5.0V (original anglais).](/docs/rockchip-rk860-datasheet/images/p14-efficiency.webp)

Efficacité par rapport au courant de charge : Vin=3.3V, 4.2V, 5.0V (original anglais).

![Ripple versus courant de charge : Vin=3.8V (original anglais).](/docs/rockchip-rk860-datasheet/images/p14-ripple.webp)

Ripple versus courant de charge : Vin=3.8V (original anglais).

![Arrêt depuis l'activation : Vin=3.8V, Vout=0.8V, Iout=7A (original anglais).](/docs/rockchip-rk860-datasheet/images/p14-shutdown.webp)

Arrêt depuis l'activation : Vin=3.8V, Vout=0.8V, Iout=7A (original anglais).

![Démarrer depuis l'activation : Vin=3.8V, Vout=0.8V, Iout=7A (original anglais).](/docs/rockchip-rk860-datasheet/images/p14-startup.webp)

Démarrer depuis l'activation : Vin=3.8V, Vout=0.8V, Iout=7A (original anglais).

![Charge transitoire: Vin=3.8V, Vout=0.8V, Iout=0,05~3A, 1A/uS (original anglais).](/docs/rockchip-rk860-datasheet/images/p14-transient1.webp)

Charge transitoire: Vin=3.8V, Vout=0.8V, Iout=0,05~3A, 1A/uS (original anglais).

![Charge transitoire: Vin=3.8V, Vout=0.8V, Iout=0.1~7A, 1A/uS (original anglais).](/docs/rockchip-rk860-datasheet/images/p14-transient2.webp)

Charge transitoire: Vin=3.8V, Vout=0.8V, Iout=0.1~7A, 1A/uS (original anglais).

![Protection en court-circuit : Vin=3.8V, Vout=0.8V, Iout=7A~short (original anglais).](/docs/rockchip-rk860-datasheet/images/p15-short1.webp)

Protection en court-circuit : Vin=3.8V, Vout=0.8V, Iout=7A~short (original anglais).

![Protection en court-circuit : Vin=3.8V, Vout=0.8V, Iout=short~7A (original anglais).](/docs/rockchip-rk860-datasheet/images/p15-short2.webp)

Protection en court-circuit : Vin=3.8V, Vout=0.8V, Iout=short~7A (original anglais).

## 6. Informations sur l'emballage {#6-package-information}

### 6.1 Informations sur la commande {#61-ordering-information}

| Appareil | Marquer | ROH | Forfait | Quantité |
| --- | --- | --- | --- | --- |
| RK860-0 | D0 | Passons | WLCSP20 (pitch 0.4mm) | 5000 pièces/bande |
| RK860-1 | D1 | Passons | WLCSP20 (pitch 0.4mm) | 5000 pièces/bande |
| RK860-2 | D2 | Passons | WLCSP20 (pitch 0.4mm) | 5000 pièces/bande |
| RK860-3 | D3 | Passons | WLCSP20 (pitch 0.4mm) | 5000 pièces/bande |

### 6.2 Marquage supérieur {#62-top-marking}

![Marquage supérieur (original anglais). DX: marque de l'appareil; YY: code de date; M: code de colis; XXXXX: numéro de lot, éventuellement lettres; première broche indiquée. Le diagramme map DA/DB/DC/DD à RK860-0/1/2/3, tandis que le tableau de commande utilise D0/D1/D2/D3. Vérifiez auprès du fournisseur.](/docs/rockchip-rk860-datasheet/images/p16-mark.webp)

Marquage supérieur (original anglais). DX: marque de l'appareil; YY: code de date; M: code de colis; XXXXX: numéro de lot, éventuellement lettres; première broche indiquée. Le diagramme map DA/DB/DC/DD à RK860-0/1/2/3, tandis que le tableau de commande utilise D0/D1/D2/D3. Vérifiez auprès du fournisseur.

### 6.3 Dimensions {#63-dimensions}

![Graphique 6-1. WLCSP20, 0.4mm pas; toutes les dimensions en mm (original anglais).](/docs/rockchip-rk860-datasheet/images/p16-dimension.webp)

Graphique 6-1. WLCSP20, 0.4mm pas; toutes les dimensions en mm (original anglais).

- La coplanarité s'applique aux pistes, aux pistes d'angle et aux pads die-attach.
- La dimension φb s'applique au terminal métallisé et est mesurée entre 0.15mm et 0.30mm depuis son extrémité. Si un rayon optionnel existe à l'autre extrémité, ne mesurez pas φb dans cette zone de rayon.
- Une dimension φb de 0.15mm est recommandée pour la mise en page des PCB.

### 6.4 Recommandations concernant la présentation {#64-layout-recommendations}

Le routage des PCB affecte directement les performances de l'appareil.

- Placer le CIN suffisamment près des broches pour minimiser l'interférence d'entrée.
- Réduire au minimum la zone de cuivre PCB associée au SW pour réduire le bruit de commutation.
- Gardez la trace de rétroaction de COUT à VOUT loin du SW pour minimiser le couplage sonore.
- Maximiser le cuivre connecté au GND pour la dissipation de chaleur et le blindage. Des traverses appropriées sous le sol améliorent la boucle de circuit.
- Gardez les tampons GND de CIN, COUT et la puce du même côté, ou assez près.
- Pour un long circuit de rétroaction, le texte original dit de suivre la figure 6-2 : placer C1 près du COUT et connecter VOUT de CAP. La présentation des cas spéciaux est indiquée à la figure 6-4 dans le corps; conservez cette différence de numérotation lors de la consultation de la source.

![Graphique 6-3. Mise en page générale des PCB (original anglais).](/docs/rockchip-rk860-datasheet/images/p17-layout1.webp)

Graphique 6-3. Mise en page générale des PCB (original anglais).

![Graphique 6-4. Mise en page des PCB pour les cas spéciaux (original anglais).](/docs/rockchip-rk860-datasheet/images/p17-layout2.webp)

Graphique 6-4. Mise en page des PCB pour les cas spéciaux (original anglais).

## 7. Gestion thermique {#7-thermal-management}

### 7.1 Aperçu général {#71-overview}

Pour la fiabilité et le fonctionnement, la température maximale absolue de jonction de RK860 doit rester inférieure à 150°C. La conception mécanique/thermale d'un smartphone, d'une tablette, d'un appareil de navigation personnel ou d'un produit similaire, son logiciel de gestion thermique et les applications thermiques les plus mauvaises peuvent exposer la jonction à des températures plus élevées. Effectuer des simulations thermiques au niveau du dispositif en utilisant la puissance mesurée pour le cas d'utilisation le plus défavorable.

### 7.2 Caractéristiques thermiques de l ' emballage {#72-package-thermal-characteristics}

L'introduction de la source appelle le tableau suivant de résistance thermique - -Tableau 1-1 , dont la légende est le tableau 7-1.

| Tableau 7-1: Paquet WLCSP20 | PD @ TA=25°C, WCSP4*5-20 / W | ΦJA, PCB à 2 couches, jonction avec l ' environnement / °C/W | ΦJC, PCB à 2 couches, jonction avec le composant / °C/W |
| --- | --- | --- | --- |
| RK860 | 0.5 | 64.44 | 17.76 |

Tableau 7-2. Températures de classification eutectique des procédés SnPb (TC)

| Épaisseur du colis | Volume < 350 mm3 | Volume ≥ 350 mm3 |
| --- | --- | --- |
| <2.5 mm | 235°C | 220°C |
| ≥2.5 mm | 220°C | 220°C |

Tableau 7-3. Températures de classification des procédés sans Pb (TC)

| Épaisseur du colis | Volume < 350 mm3 | Volume 350–2000 mm3 | Volume > 2000 mm3 |
| --- | --- | --- | --- |
| <1.6 mm | 260°C | 260°C | 260°C |
| 1.6 mm–2.5 mm | 260°C | 250°C | 245°C |
| >2.5 mm | 250°C | 245°C | 245°C |

1. Le fabricant de l'appareil, mais non l'assembleur/utilisateur de la carte, peut permettre à la température maximale du colis TP de dépasser les valeurs des références sources - -Tableaux 1-2 ou 1-3- (les tableaux affichés sont 7-2 et 7-3). Un Tp plus élevé ne change pas la température de classification Tc.
2. Le volume de colis exclut les terminaux externes tels que les boules, les bosses, les terrains et les conduites, et les puits de chaleur non intégrés.
3. La température maximale des composants pendant le réécoulement dépend de l'épaisseur et du volume du colis. Le réécoulement de la convection réduit les gradients de température entre les paquets, mais les gradients causés par différentes masses thermiques SMD peuvent rester.
4. Les niveaux d'humidité-sensibilité pour les composants destinés à être assemblés sans Pb doivent être évalués en utilisant les températures et profils de classification sans Pb cités par les tableaux . Ces références de sources sont incohérentes et nécessitent une vérification.
5. Les emballages SMD classés selon un niveau de sensibilité à l'humidité donné selon les procédures/critères J-STD-020, JESD22-A112 (rescindés) ou IPC-SM-786 (rescindés) précédents ne doivent pas être reclassifiés à moins qu'un niveau de classification modifié ou une température de classement supérieure ne soit souhaité.

Tableau 7-4. Profils de refluage de classement

| Caractéristique du profil | Montage eutectique Sn-Pb | Montage sans Pb |
| --- | --- | --- |
| Préchauffe/soupir minimum Tsmin | 100°C | 150°C |
| Préchauffage/soupir maximum Tsmax | 150°C | 200°C |
| Temps Tsmin à Tsmax, ts | 60–120 s | 60–120 s |
| Moyenne de la montée en charge Tsmax à Tp | ≤3°C/s | ≤3°C/s |
| Température du liquide TL | 183°C | 217°C |
| Temps à liquide tL | 60–150 s | 60–150 s |
| Température maximale du colis Tp* | Source: Tableau 1-2 (réel 7-2) | Source : Tableau 1-3 (réel 7-3) |
| Temps tp** dans la zone 5°C de la température de classification spécifiée Tc | 20** s | 30** s |
| Moyenne de la réduction de la rampe Tp à Tsmax | ≤6°C/s | ≤6°C/s |
| Temps entre 25°C et le pic | ≤6 min | ≤8 min |

* La tolérance pour la température de profil Tp est un minimum fournisseur et un maximum utilisateur.

** La tolérance pour le temps à la température de profil Tp est un minimum du fournisseur et un maximum de l'utilisateur.

1. Les températures se réfèrent au centre du colis sur la surface du corps orientée vers le haut pendant le reflow (boug en vie; la source le mal orthographie -boug en mouvement). Si les pièces sont redessinées dans une autre orientation, comme le tube mort, Tp doit être à ±2°C de Tp en forme de tube vivant et respecter Tc; sinon, ajuster le profil. Pour une mesure précise de la température corporelle maximale, consultez les recommandations du thermocouple JEP140.
2. Ces profils sont pour la classification/préconditionnement, et non pour le montage de cartes. Élaborer des profils d'assemblage pour le procédé réel et la conception de la carte sans dépasser les paramètres mentionnés par la source comme - -Tableau 1-4 - (tableau 7-4). Par exemple, avec Tc=260°C et Tp time=30 secondes : le fournisseur doit atteindre au moins 260°C et passer au moins 30 secondes au-dessus de 255°C ; l'utilisateur ne doit pas dépasser 260°C ou 30 secondes au-dessus de 255°C.
3. Chaque composant de la charge d'essai doit satisfaire aux exigences relatives au profil de classification.
4. Les emballages SMD déjà classés selon un niveau de sensibilité à l'humidité selon les procédures/critères J-STD-020, JESD22-A112 (rescindés) ou IPC-SM-786 (rescindés) précédents ne doivent pas être reclassifiés à moins qu'un changement de niveau de classification ou une température de classement supérieure ne soit souhaité.

![Profil de classification (sous-titre : -Figure 5-1, original anglais).](/docs/rockchip-rk860-datasheet/images/p20-reflow.webp)

Profil de classification (sous-titre : -Figure 5-1, original anglais).

## Questions de source et limite de vérification {#source-issues-and-verification-boundary}

- PDF p6: Les unités PFET/FNET ne sont pas d'accord avec la p10; les deux formulaires sont conservés ci-dessus.
- PDF p6 versus p16: dimensions nominales du colis 1.65 × 2.05 diffèrent du dessin de dimension 1.61±0.025 × 2.01±0.025; confirmer le dessin de l'emballage applicable.
- PDF p7–8 nécessite au moins deux condensateurs d'entrée 10uF; p9 liste CIN>10uF. Les deux sont conservés, et non assimilés silencieusement.
- PDF p12 Le champ RESET manque d'une affectation de bits unique en bits 3:0.
- PDF p16: D0–D3 marquages de commande par rapport au diagramme DA–DD.
- Les renvois aux tableaux et aux figures des chapitres 6 à 7 sont incohérents, y compris les tableaux 6-2 versus 6-4 et les tableaux 1-1/1-2/1-3/4.2 versus les tableaux du chapitre 7.
- Ipeak/Ivalley sont décrits comme des courants maximaux, mais leurs valeurs apparaissent dans la colonne MIN de la table électrique d'origine; ce placement est conservé.
- Les adresses de registre, les valeurs de réinitialisation, les limites numériques et les cessions de variantes n'ont pas été modifiées. Aucune compatibilité spécifique au tableau ArmSoM ou résultat mesuré n'a été déduit.

## Références officielles {#official-references}

- [Documentation de la carte ArmSoM](https://docs.armsom.org/)
- [Site officiel de la puce de roche](https://www.rock-chips.com/)

{% endraw %}
