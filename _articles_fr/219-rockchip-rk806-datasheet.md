---
title: 'Rockchip RK806 fiche technique: canaux électriques, registres et limites électriques'
description: 'Rockchip RK806 fiche technique: canaux électriques, registres et limites électriques — Rev1.3'
excerpt: 'Rockchip RK806 fiche technique: canaux électriques, registres et limites électriques'
translation_key: 219-rockchip-rk806-datasheet
slug: 219-rockchip-rk806-datasheet
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: hardware
products: []
tags:
- ArmSoM
- Rockchip
- RK806
- fiche technique
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RK806 fiche technique: canaux électriques, registres et limites électriques

Cette référence de plate-forme ArmSoM documente la RK806 IC; elle n'établit pas de compatibilité avec une carte ArmSoM particulière. Vérifiez la variante exacte RK806, schématique, rails et BSP. Les circuits d'application et les données de performance sont des exemples de puces de roche, et non des tests matériels ArmSoM. Aucune version SDK/kernel n'est spécifiée. Source : la version anglaise de la page RK806 Rev1.3 PDF datée du 2023-10-19 (couverture :Oct.2023). Tous les chiffres33 sont des originaux anglais indépendants. La couverture, la révision-histoire et les questions juridiques/contacts non techniques sont omises; les conditions techniques et les écarts de source sont conservés.

## 1.1 Aperçu {#11-overview}

RK806 est un IC de gestion de puissance complexe qui fournit une solution complète avec quelques composants externes. Dix convertisseurs DC-DC synchrones à pas en baisse utilisent un contrôle à base d'ondulations pour une réponse rapide à la charge. Leurs tensions de sortie peuvent changer dynamiquement avec l'état de fonctionnement du processeur pour maximiser l'efficacité; la plupart des canaux sont configurés sur I2C ou SPI. Un démarrage doux réduit le courant d'inrush. La fréquence de commutation et la méthode de contrôle2MHz réduisent l'inductance/capacité externe. Six canaux LDO acceptent des entrées jusqu'à 2V pour l'efficacité de conversion; cinq autres LDO NMOS sont intégrés. Toutes les tensions de sortie LDO sont configurables sur I2C/SPI. Le séquençage de puissance/down basé sur OTP est configurable pour des séquences personnalisées. Deux appareils RK806 peuvent coopérer en tant que maître/esclave avec une alimentation synchronisée vers le haut/vers le bas. Paquet : QFN68,7.0×7.0mm, 0.35mm pas.

## 1.2 Caractéristiques {#12-features}

Plage d'entrée2.7–5.5V; courant de réserve faible10uA. Chaque plage de sortie listée est 0.5–3.4V. BUCK1:6.5A maximum; BUCK2/3/4:5A; BUCK5/6/7/8/9/10:3A, tous avec une réponse transitoire très rapide. NLDO1/2/5:300mA; NLDO3/4:500mA; PLDO1/4:500mA; PLDO2/3/5:300mA; VCCIO:300mA. Les programmes OTP séquençage et tension. La coopération double-PMIC et la communication I2C/SPI sont prises en charge ;7×7mm QFN68 paquet.

## 1.3 Diagramme de bloc {#13-block-diagram}

![Figure 1 - Diagramme de bloc fonctionnel](/docs/rockchip-rk806-datasheet/images/figure-1-1.webp)

Fig.1-1 Diagramme de bloc fonctionnel — original anglais, Rev1.3, PDF page 9.

## 1.4 Applications typiques {#14-typical-applications}

![Demande unique RK806](/docs/rockchip-rk806-datasheet/images/figure-1-2.webp)

Demande RK806 unique — original anglais, Rev1.3, PDF page 10.

![Deux RK806, I2C](/docs/rockchip-rk806-datasheet/images/figure-1-3.webp)

Deux RK806, I2C — original anglais, Rev1.3, page 11 du PDF.

![Deux RK806, SPI](/docs/rockchip-rk806-datasheet/images/figure-1-4.webp)

Deux RK806, SPI — original anglais, Rev1.3, page 11 du PDF.

## 2 Informations sur l'emballage {#2-package-information}

RK806-1/-2/-3 sont RoHS QFN68(7×7), fournis2000 pièces par bande et5 bandes par boîte sur bobines. Marquage : marque Rockchip; nom de la puce RKXXXX; sous-traitant ABC; lot de die XXXXXX; date DEFG; sous-lot NXXXXXX FXX OSAT. Les trois illustrations de marquage identifient la broche1. Sensibilité à l'humidité MSL3; matériau de finition/pin en plomb Sn. La coplanarité s'applique aux pistes, aux pistes d'angle et au pad die-attach. La dimension b s'applique aux bornes métallisées, mesurées à partir de l'extrémité 0,15–0.30mm, à l'exclusion de tout rayon optionnel à l'autre extrémité.

| Appareil commandé | ROH | Forfait | Emballage |
| --- | --- | --- | --- |
| RK806-1 | ROH | QFN68 (7×7) | 2000 pièces/bande;5 bandes/boîte; bobines |
| RK806-2 | ROH | QFN68 (7×7) | 2000 pièces/bande;5 bandes/boîte; bobines |
| RK806-3 | ROH | QFN68 (7×7) | 2000 pièces/bande;5 bandes/boîte; bobines |

![Marquage supérieur RK806-1](/docs/rockchip-rk806-datasheet/images/figure-mark-1.webp)

Le marquage supérieur RK806-1 — original anglais, Rev1.3, page 12 du PDF.

![Marquage supérieur RK806-2](/docs/rockchip-rk806-datasheet/images/figure-mark-2.webp)

Le marquage supérieur RK806-2 — original anglais, Rev1.3, PDF page 12.

![Marquage supérieur RK806-3](/docs/rockchip-rk806-datasheet/images/figure-mark-3.webp)

RK806-3 marquage supérieur — original anglais, Rev1.3, PDF page 13.

![Figure 2-1 Dimensions QFN68](/docs/rockchip-rk806-datasheet/images/figure-2-1.webp)

Fig.2-1 Dimensions QFN68 — Original anglais, Rev1.3, PDF page 13.

| Symbole | Minimum/mm | Nominal/mm | Maximum/mm |
| --- | --- | --- | --- |
| A | 0.80 | 0.85 | 0.90 |
| A1 | - | 0.02 | 0.05 |
| b | 0.10 | 0.15 | 0.20 |
| b1 | 0,08 REF |  |  |
| C | 0.18 | 0.20 | 0.25 |
| D | 6.90 | 7.00 | 7.10 |
| D2 | 5.39 | 5.49 | 5.59 |
| e | 0,35BSC |  |  |
| Nd | 5.60BSC |  |  |
| E | 6.90 | 7.00 | 7.10 |
| E2 | 5.39 | 5.49 | 5.59 |
| Ne | 5.60BSC |  |  |
| L | 0.35 | 0.40 | 0.45 |
| L1 | 0.10BSC |  |  |
| L2 | 0.35 | 0.40 | 0.45 |
| k | 0.20 | - | - |
| h | 0.30 | 0.35 | 0.40 |
| AAaa | 0.07 |  |  |
| Voir | 0.08 |  |  |
| Ccc | 0.10 |  |  |
| Dj | 0.10 |  |  |
| Eee | 0.10 |  |  |
| - Oui. | 0.05 |  |  |

Les cellules de tolérance REF/BSC et géométriques à valeur unique couvrent les colonnes min/nom/max de la source; la valeur est montrée une fois, et non pas un minimum indépendant.

![Fig.2-2 Affectation des broches, tangage0.35mm](/docs/rockchip-rk806-datasheet/images/figure-2-2.webp)

Fig.2-2 Affectation des épingles, pitch0.35mm — original anglais, Rev1.3, page 14 du PDF.

| Épingle | Nom | Descriptif | I/O |
| --- | --- | --- | --- |
| 1 | VCC9 | Alimentation en électricité de 9 $. | I |
| 2 | SYNC | Le signal de synchronisation maître et esclave. | I/O |
| 3 | SYNC_CLK | 32k synchronisation clk. | I/O |
| 4 | PWRON | Puissance sur la clé. La résistance interne au traction est d'environ 45 K à VCCA. | I |
| 5 | VOUT8 | Tension de retour de sortie de $8. | I |
| 6 | SW8 | Un nœud de 8 dollars. | O |
| 7 | VCC8 | Alimentation en énergie de 8 $. | I |
| 8 | NLDO5 | Sortie NMOS LDO5. | O |
| 9 | VCC14 | Alimentation en NLDO4/5. | I |
| 10 | NLDO4 | Sortie NMOS LDO4. | O |
| 11 | NLDO3 | Sortie NMOS LDO3. | O |
| 12 | NLDO2 | Sortie NMOS LDO2. | O |
| 13 | VCC13 | Alimentation en NLDO1/2/3. | I |
| 14 | NLDO1 | Sortie NMOS LDO1. | O |
| 15 | MOSI/SDA | - SPI MOSI. C'est le SDA. | I/O |
| 16 | MISO/PWRCRTL3 | - Une idée de l'I.S.M. Contrôle PWRCRTL3. | I/O |
| 17 | CLK/SCL | - C'est un flic. C'est un SCL. | I |
| 18 | CS | Sélectionnez le mode SPI/I2C lors de l'alimentation. (mode I2C lors de la connexion à VCCA, mode SPI lorsque vous ne vous connectez pas à VCCA). En mode SPI, utiliser pour la broche CS de SPI | I |
| 19 | INT | Interruption. | O |
| 20 | VCCIO | Produit pour I2C/SPI. | O |
| 21 | VCCA | Alimentation analogique. Alimentation en PLDO6/RESETB/INT et logique du système. | I |
| 22 | VCC4 | Alimentation électrique de 4 dollars. | I |
| 23 | SW4 | Un nœud de 4 dollars. | O |
| 24 | VOUT4 | Tension de retour de sortie de $4. | I |
| 25 | VOUT10 | Tension de retour de sortie de $10. | I |
| 26 | SW10 | Un nœud de 10 dollars. | O |
| 27 | VCC10 | Alimentation électrique de 10 dollars. | I |
| 28 | VCC6 | Alimentation en dollars 6. | I |
| 29 | SW6 | Un nœud de 6 dollars. | O |
| 30 | VOUT6 | Tension de retour de sortie de $6. | I |
| 31 | FB6 | Tension de retour de résistance divisée étendue de $6. | I |
| 32 | VDC | Puissance VDC sur signal. | I |
| 33 | VCC2 | Alimentation en énergie de 2 dollars. | I |
| 34 | VCC2 | Alimentation en énergie de 2 dollars. | I |
| 35 | SW2 | Un nœud de commutation de $2. | O |
| 36 | SW2 | Un nœud de commutation de $2. | O |
| 37 | VOUT2 | Tension de retour de sortie de $2. | I |
| 38 | FB2 | Tension de retour externe de résistance divisée de $2. | I |
| 39 | EXT_EN | Commande étendue DCDC activé. Master/Slave selection. | I/O |
| 40 | RESETB | Réinitialisez l'AP. La capacité équivalente de ce pied à GND ne peut pas être supérieure à 0,3uF | I/O |
| 41 | VOUT7 | Tension de retour de sortie de $7. | I |
| 42 | SW7 | Un nœud de 7 dollars. | O |
| 43 | VCC7 | Alimentation en énergie de 7 dollars. | I |
| 44 | VCC5 | Alimentation en énergie de 5 dollars. | I |
| 45 | SW5 | Le nœud de commutation de $5. | O |
| 46 | VOUT5 | Tension de retour de sortie de $5. | I |
| 47 | FB5 | Tension de retour externe de résistance divisée de $5. | I |
| 48 | FB1 | Tension de retour externe de résistance divisée de $1. | I |
| 49 | VOUT1 | Tension de retour de sortie de $1. | I |
| 50 | SW1 | Un nœud de commutation de dollars1. | O |
| 51 | SW1 | Un nœud de commutation de dollars1. | O |
| 52 | VCC1 | Alimentation électrique de 1 dollar. | I |
| 53 | VCC1 | Alimentation électrique de 1 dollar. | I |
| 54 | VCC3 | Alimentation en énergie de 3 dollars. | I |
| 55 | SW3 | Le nœud de commutation de $3. | O |
| 56 | VOUT3 | Tension de retour de sortie de $3. | I |
| 57 | PLDO3 | Sortie PMOS LDO3. | O |
| 58 | PLDO2 | Sortie PMOS LDO2. | O |
| 59 | VCC11 | Alimentation en PLDO1/2/3. | I |
| 60 | PLDO1 | Sortie PMOS LDO1. | O |
| 61 | PWRCRTL2 | Contrôle PWRCRTL2. | I/O |
| 62 | PWRCRTL1 | Contrôle PWRCRTL1. | I/O |
| 63 | PLDO4 | Sortie PMOS LDO4. | O |
| 64 | VCC12 | Alimentation en PLDO4/5. | I |
| 65 | PLDO5 | Sortie PMOS LDO5. | O |
| 66 | FB9 | Tension de retour externe en mode résistance divisée de $9. | I |
| 67 | VOUT9 | Tension de retour de sortie de $9. | I |
| 68 | SW9 | Un nœud de 9 dollars. | O |
| Exposé | ePAD | Sol |  |

## 3 Caractéristiques électriques {#3-electrical-characteristics}

Le dépassement des valeurs maximales absolues peut endommager de façon permanente le dispositif et compromettre la fiabilité et la sécurité du système. L'opération fonctionnelle en dehors des conditions recommandées n'est pas garantie. Sauf indication contraire, les données électriques typiques utilisent VCCA=5.0V,TA=25°C. VCCA est la fourniture analogique et doit être ≥VCC1–VCC14. Les orthographes sources EST_EN et SYNS_CLK dans la table électrique sont conservées, distinctes de EXT_EN/SYNC_CLK ailleurs. Les lignes de précision NLDO/PLDO donnent souvent0.99/1/1.01V tandis que leurs notes nomment différentes tensions nominales; les deux colonnes sont conservées sans corriger silencieusement la source.

### 3.1 Evaluations maximales absolues {#31-absolute-maximum-ratings}

| Paramètre | Min. | Max. | Unité |
| --- | --- | --- | --- |
| Plage de tension toutes les broches | -0.3 | 6.5 | V |
| Plage de tension sur les broches SWx | -0.3（-2V pour &lt;20ns et - 3.5V pour &lt;10ns） | 6.5(7V pour &lt;20ns) | V |
| Plage de température de stockage, T S | -40 | 150 | ℃ |
| Plage de température de fonctionnement, T J | -40 | 125 | ℃ |
| Température maximale de soudure, T SOLDATEUR |  | 300 | ℃ |

### 3.2 Conditions d ' exploitation recommandées {#32-recommended-operating-conditions}

| Paramètre | Min. | Typique | Max. | Unité |
| --- | --- | --- | --- | --- |
| Plage de tension sur les broches VCCx/VCCA/SYNC/ SYNC_CLK/VDC/PWRON/EST_EN/CS/RESETB/INT | 2.7 | 5 | 5.5 | V |
| Dissipation de puissance |  |  | 2 | W |
| Plage de tension sur la broche VCCIO/MOSI/MISO/ PWRCRTL1/ PWRCRTL2 | 1.62 |  | 3.4 | V |

| Paramètre | Symbole | État/note | Min. | Typique | Max. | Unité |
| --- | --- | --- | --- | --- | --- | --- |
| Interface I2C (7bits Adresse I2C :L'adresse Master I2C est 0x23, l'adresse Esclave I2C est 0x25) |  |  |  |  |  |  |
| Fréquence d'horloge SCL | f SCL |  |  |  | 1000 | KHz |
| INVESTISSEMENT LOGIQUE |  |  |  |  |  |  |
| Tension de niveau inférieur d'entrée:PWRON,SYNC,SYNS_CLK | V IL |  |  |  | 0.3+VCCA | V |
| Tension de niveau inférieur d'entrée: VDC | V IL1 |  |  |  | 0.65 | V |
| Puissance de sortie à haut niveau: MOSI,MISO,CS,PWRCRTL1/2, RESETB,INT | V IH1 |  | VCCIO*0,7 |  | 0.3+VCCIO | V |
| Tension de haute tension d'entrée: PWRON, VCCx, VCCA,SYNC, SYNC_CLK | V IH2 |  | VCCA*0,7 |  | 0.3+VCCA | V |
| Tension de haut niveau d'entrée: VDC | V IH3 |  | 0.88 |  |  | V |

### 3.3 Caractéristiques en courant continu {#33-dc-characteristics}

| Paramètre | Symbole | État/note | Min. | Typique | Max. | Unité |
| --- | --- | --- | --- | --- | --- | --- |
| Dissipation de puissance |  |  |  |  |  |  |
| Arrêt actuel | Écrit |  |  | 10 | 12 | uA |
| Puissance sur courant 1: Tous les dollars, puissance sur LDOs, charge Null | Iq1 |  |  | 1.8 |  | mA |
| Puissance et courant de sommeil: Tous les dollars, puissance des DSL, mode basse puissance, mode sommeil, charge Null | Illeep |  |  | 0.85 |  | mA |
| Caractéristiques du système |  |  |  |  |  |  |
| Seuil VB_UV, lorsque la tension VCCx est inférieure à elle, le PMIC serait arrêté. | Vuv | 2.7V~3.4 V par I2C programmé. Typique est 2.7V. VB_UV_SEL=0b000 | 2.646 | 2.7 | 2.754 | V |
|  |  | VB_UV_SEL=0b011 | 2.94 | 3.0 | 3.06 | V |
|  |  | VB_UV_SEL=0b111 | 3.332 | 3.4 | 3.468 | V |
| Seuil VB_LO, lorsque la tension VCCx est inférieure à elle, le PMIC serait arrêté ou interrompu. | Vlo | 2.8V~3.5 V par I2C programmé. Typique est 3.2V. VB_LO_SEL= 0b000 | 2.744 | 2.8 | 2.856 | V |
|  |  | VB_LO_SEL= 0b100 | 3.136 | 3.2 | 3.264 | V |
|  |  | VB_LO_SEL= 0b111 | 3.43 | 3.5 | 3.57 | V |
| Seuil VB_OV, lorsque la tension VCCx est plus élevée que lui, le PMIC serait arrêté. | Vov |  | 5.8 | 6.0 | 6.2 | V |
| Seuil TSD, lorsque la température est plus élevée que lui, le CMI serait arrêté. | Tsd | 140/160 °C par I2C/SPI programmé. Typique est 160°C. TSD_TEMP=0b0 | 135 | 140 | 145 | ℃ |
|  |  | TSD_TEMP=0b1 | 155 | 160 | 165 | ℃ |
| Seuil d'avertissement T, lorsque la température est supérieure à elle, interrompre se produit. | Twa | 85 ~ 115 °C par I2C/SPI programmé. Typique est 115°C. HOTDIE_TEMP[ 1:0]=0b00 | 80 | 85 | 90 | ℃ |
|  |  | HOTDIE_TEMP= 0b01 | 90 | 95 | 100 | ℃ |
|  |  | HOTDIE_TEMP= 0b10 | 100 | 105 | 110 | ℃ |
|  |  | HOTDIE_TEMP= 0b11 | 110 | 115 | 120 | ℃ |
| Longs temps de la touche PWRON | Tlp | 6s~12s par I2C/SPI programmé. Typique est 6s. PWRON_LP_OFF_TIME=0b00 | 5.76 | 6 | 6.24 | s |
|  |  | PWRON_LP_OFF_TIME=0b01 | 7.68 | 8 | 8.32 | s |
|  |  | PWRON_LP_OFF_TIME=0b10 | 9.6 | 10 | 10.4 | s |
|  |  | PWRON_LP_OFF_TIME=0b11 | 11.52 | 12 | 12.48 | s |
| La fréquence de l'oscillateur RC est de 32.768 kHz | Horloge 32KHz |  | 31.45 | 32.768 | 34.08 | kHz |
| Presse courte PWRON temps clé | Tst | 20ms/500ms par I2C/SPI programmé et OTP programmé. Typique est 500ms. PWRON_ON_TIME=0b0 | 480 | 500 | 520 | ms |
|  |  | PWRON_ON_TIME=0b1 | 19.2 | 20 | 20.8 | ms |
| Démarrer la séquence |  |  |  |  |  |  |
| Intervalles 1mS entre les canaux pour démarrer |  |  | 0.96 | 1 | 1.04 | mS |
| BUCK1: convertisseur de réponse transitoire à charge rapide |  |  |  |  |  |  |
| Plage de tension d'alimentation d'entrée | Vcc1 |  | 2.7 |  | 5.5 | V |
| Voltage de rétroaction, par défaut | Vfb1 | Sélection du diviseur de résistance externe, R1=R2=100K | 0.99 | 1.0 | 1.01 | V |
| Référence de la rétroaction interne | Vref_exfb | Désactiver par défaut. Activer dans Enregistrer 0xFD&lt;0&gt;=1. | 0.495 | 0.5 | 0.505 | V |
| Précision de la tension de sortie @ toutes les charges @ toutes les plages de tension d'entrée | Vfb1 | Si le mode de partage interne est sélectionné : 0.5V~3.4V par I2C/SPI programmé. Typique est 0.8V.Ajustez dans Enregistrer 0x1A, Step=6.25mV. | 0.792 | 0.8 | 0.808 | V |
| Charger la réponse transitoire L=0,22uH, Cout=66uF. | Vdrop1 | 0.65A à 6.5A, 1A/uS, Vout=0.8V |  | 38 |  | mV |
| Courant de sortie nominal | Imax1 |  | 6.5 |  |  | A |
| Fréquence de commutation en mode CCM (Vin=3.8V,Vout=1.5V) | Fsw1 | Vin-Vout&gt;1.5V | 1.89 | 2.1 | 2.31 | MHz |
| Efficacité de conversion (Vin=4.2V,Vout=0.8V) |  | Iout=6,5A Iout=1,5A Iout=0,65A |  | 68 85 81 |  | % |
| BUCK2: convertisseur de réponse transitoire à charge rapide |  |  |  |  |  |  |
| Plage de tension d'alimentation d'entrée | Vcc2 |  | 2.7 |  | 5.5 | V |
| Voltage de rétroaction, par défaut | Vfb2 | Sélection du diviseur de résistance externe, R1=R2=100K | 0.99 | 1.0 | 1.01 | V |
| Référence de la rétroaction interne | Vref_exfb | Désactiver par défaut. Activer dans Enregistrer 0xFD&lt;1&gt;=1. | 0.495 | 0.5 | 0.505 | V |
| Précision de la tension de sortie @ toutes les charges @ toutes les plages de tension d'entrée | Vfb2 | Si le mode de partage interne est sélectionné : 0.5V~3.4V par I2C /SPI programmé. Typique est 0.8V. Ajuster dans l'enregistrement 0x1B, Étape=6.25mV. | 0.792 | 0.8 | 0.808 | V |
| Charger la réponse transitoire L=0,22uH, Cout=66uF. | Vdrop2 | 0.5A à 5A, 1A/uS, Vout=0.8V |  | 30 |  | mV |
| Courant de sortie nominal | 1max2 |  | 5 |  |  | A |
| Fréquence de commutation en mode CCM (Vin=3.8V,Vout=1.5V) | Fsw2 | Vin-Vout&gt;1.5V | 1.89 | 2.1 | 2.31 | MHz |
| Efficacité de conversion (Vin=4.2V,Vout=0.8V) |  | Iout=5A Iout=1A Iout=0,5A |  | 67 84 81 |  | % |
| BUCK3: convertisseur de réponse transitoire à charge rapide |  |  |  |  |  |  |
| Plage de tension d'alimentation d'entrée | Vcc3 |  | 2.7 |  | 5.5 | V |
| Précision de la tension de sortie @ toutes les charges @ toutes les plages de tension d'entrée | Vbuck3 | 0.5V~3.4V par I2C /SPI programmé. Typique est 0.8V. Régler dans l'enregistrement 0x1C, Étape=6.25mV | 0.792 | 0.8 | 0.808 | V |
| Charger la réponse transitoire L=0,22uH, Cout=66uF. | Vdrop3 | 0.5A à 5.0A, 1A/uS, Vout=0.8V |  | 30 |  | mV |
| Courant de sortie nominal | Imax3 |  | 5 |  |  | A |
| Fréquence de commutation en mode CCM (Vin=3.8V,Vout=1.5V) | Fsw3 | Vin-Vout&gt;1.5V | 1.89 | 2.1 | 2.31 | MHz |
| Efficacité de conversion (Vin=4.2V,Vout=0.8V) |  | Iout=5A Iout=1A Iout=0,5A |  | 66 84 82 |  | % |
| BUCK4: convertisseur de réponse transitoire à charge rapide |  |  |  |  |  |  |
| Plage de tension d'alimentation d'entrée | Vcc4 |  | 2.7 |  | 5.5 | V |
| Précision de la tension de sortie @ toutes les charges @ toutes les plages de tension d'entrée | Vfb4 | 0.5V~3.4V par I2C /SPI programmé. Typique est 0.8V. Ajuster dans l'enregistrement 0x1D, Étape=6.25mV | 0.792 | 0.8 | 0.808 | V |
| Charger la réponse transitoire L=0,22uH, Cout=66uF. | Vdrop4 | 0.5A à 5A, 1A/uS, Vout=0.8V |  | 22 |  | mV |
| Courant de sortie nominal | Imax4 |  | 5 |  |  | A |
| Fréquence de commutation en mode CCM (Vin=3.8V,Vout=1.5V) | Fsw4 | Vin-Vout&gt;1.5V | 1.89 | 2.1 | 2.31 | MHz |
| Efficacité de conversion (Vin=4.2V,Vout=0.8V) |  | Iout=5A Iout=1A Iout=0,5A |  | 66 84 82 |  | % |
| BUCK5: convertisseur de réponse transitoire à charge rapide |  |  |  |  |  |  |
| Plage de tension d'alimentation d'entrée | Vcc5 |  | 2.7 |  | 5.5 | V |
| Voltage de rétroaction, par défaut | Vfb5 | Sélection du diviseur de résistance externe, R1=R2=100K. | 0.99 | 1.0 | 1.01 | V |
| Référence de la rétroaction interne | Vref_exfb | Désactiver par défaut. Activer dans Enregistrer 0xFD&lt;4&gt;=1. | 0.495 | 0.5 | 0.505 | V |
| Précision de la tension de sortie @ toutes les charges @ toutes les plages de tension d'entrée | Vfb5 | Si le mode de partage interne est sélectionné : 0.5V~3.4V par I2C /SPI programmé. Typique est 0.8V. Ajuster dans l'enregistrement 0x1E, Étape=6.25mV. | 0.792 | 0.8 | 0.808 | V |
| Charger la réponse transitoire L=470nH, Cout=44uF. | Vdrop5 | 0.3A à 3A, 1A/uS, Vout=0.8V |  | 20 |  | mV |
| Courant de sortie nominal | Imax5 |  | 3 |  |  | A |
| Fréquence de commutation en mode CCM (Vin=3.8V,Vout=1.5V) | Fsw5 | Vin-Vout&gt;1.5V | 1.89 | 2.1 | 2.31 | MHz |
| Efficacité de conversion (Vin=4.2V,Vout=0.8V) |  | Iout=3A Iout=1A Iout=0,25A |  | 65 82 81 |  | % |
| BUCK6: convertisseur de réponse transitoire à charge rapide |  |  |  |  |  |  |
| Plage de tension d'alimentation d'entrée | Vcc6 |  | 2.7 |  | 5.5 | V |
| Voltage de rétroaction, par défaut | Vfb6 | Sélection du diviseur de résistance externe, R1=R2=100K. | 0.99 | 1.0 | 1.01 | V |
| Référence de la rétroaction interne | Vref_exfb | Désactiver par défaut. Activer dans Enregistrer 0xFD&lt;5&gt;=1. | 0.495 | 0.5 | 0.505 | V |
| Précision de la tension de sortie @ toutes les charges @ toutes les plages de tension d'entrée | Vfb6 | Si le mode de partage interne est sélectionné : 0.5V~3.4V par I2C/SPI programmé. Typique est 0.8V. Ajuster dans l'enregistrement 0x1F, Étape=6.25mV. | 0.792 | 0.8 | 0.808 | V |
| Charger la réponse transitoire L=470nH, Cout=44uF. | Vdrop6 | 0.3A à 3A, 1A/uS, Vout=0.8V |  | 20 |  | mV |
| Courant de sortie nominal | 1max6 |  | 3 |  |  | A |
| Fréquence de commutation en mode CCM (Vin=3.8V,Vout=1.5V) | Fsw6 | Vin-Vout&gt;1.5V | 1.89 | 2.1 | 2.31 | MHz |
| Efficacité de conversion (Vin=4.2V,Vout=0.8V) |  | Iout=2,5A Iout=1A Iout=0,25A |  | 65 82 81 |  | % |
| BUCK7: convertisseur de réponse transitoire à charge rapide |  |  |  |  |  |  |
| Plage de tension d'alimentation d'entrée | Vcc7 |  | 2.7 |  | 5.5 | V |
| Précision de la tension de sortie @ toutes les charges @ toutes les plages de tension d'entrée | Vfb7 | 0.5V~3.4V par I2C /SPI programmé. Typique est 0.8V. Ajuster dans l'enregistrement 0x20, Étape=6.25mV. | 0.792 | 0.8 | 0.808 | V |
| Charger la réponse transitoire L=470nH, Cout=44uF. | Vdrop7 | 0.3A à 3A, 1A/uS, Vout=0.8V |  | 22 |  | mV |
| Courant de sortie nominal | Imax7 |  | 3 |  |  | A |
| Fréquence de commutation en mode CCM (Vin=3.8V,Vout=1.5V) | Fsw7 | Vin-Vout&gt;1.5V | 1.89 | 2.1 | 2.31 | MHz |
| Efficacité de conversion (Vin=4.2V,Vout=0.8V) |  | Iout=3A Iout=1A Iout=0,25A |  | 65 82 81 |  | % |
| BUCK8: convertisseur de réponse transitoire à charge rapide |  |  |  |  |  |  |
| Plage de tension d'alimentation d'entrée | Vcc8 |  | 2.7 |  | 5.5 | V |
| Précision de la tension de sortie @ toutes les charges @ toutes les plages de tension d'entrée | Vfb8 | 0.5V~3.4V par I2C / SPI programmé. Typique est 0.8V. Ajuster dans l'enregistrement 0x21, Étape=6.25mV | 0.792 | 0.8 | 0.808 | V |
| Charger la réponse transitoire L=470nH, Cout=44uF. | Vdrop8 | 0.3A à 3A, 1A/uS, Vout=0.8V |  | 22 |  | mV |
| Courant de sortie nominal | Imax8 |  | 3 |  |  | A |
| Fréquence de commutation en mode CCM (Vin=3.8V,Vout=1.5V) | Fsw8 | Vin-Vout&gt;1.5V | 1.89 | 2.1 | 2.31 | MHz |
| Efficacité de conversion (Vin=4.2V,Vout=0.8V) |  | Iout=3A Iout=1A Iout=0,25A |  | 65 82 81 |  | % |
| BUCK9: convertisseur de réponse transitoire à charge rapide |  |  |  |  |  |  |
| Plage de tension d'alimentation d'entrée | Vcc9 |  | 2.7 |  | 5.5 | V |
| Voltage de rétroaction, par défaut | Vfb9 | Sélection du diviseur de résistance externe, R1=R2=100K. | 0.99 | 1.0 | 1.01 | V |
| Référence de la rétroaction interne | Vref_exfb | Désactiver par défaut. Activer dans Enregistrer 0xFE&lt;0&gt;=1. | 0.495 | 0.5 | 0.505 | V |
| Précision de la tension de sortie @ toutes les charges @ toutes les plages de tension d'entrée | Vfb9 | Si le mode de partage interne est sélectionné : 0.5V~3.4V par I2C / SPI programmé. Typique est 0.8V. Ajuster dans l'enregistrement 0x22, Étape=6.25mV | 0.784 | 0.8 | 0.816 | V |
| Charger la réponse transitoire L=470nH, Cout=44uF. | Vdrop9 | 0.3A à 3A, 1A/uS, Vout=0.8V |  | 20 |  | mV |
| Courant de sortie nominal | Imax9 |  | 3 |  |  | A |
| Fréquence de commutation en mode CCM (Vin=3.8V,Vout=1.5V) | Fsw9 | Vin-Vout&gt;1.5V | 1.89 | 2.1 | 2.31 | MHz |
| Efficacité de conversion (Vin=4.2V,Vout=0.8V) |  | Iout=3A Iout=1A Iout=0,25A |  | 65 82 81 |  | % |
| BUCK10: convertisseur de réponse transitoire à charge rapide |  |  |  |  |  |  |
| Plage de tension d'alimentation d'entrée | Vcc10 |  | 2.7 |  | 5.5 | V |
| Précision de la tension de sortie @ toutes les charges @ toutes les plages de tension d'entrée | Vfb10 | 0.5V~3.4V par I2C / SPI programmé. Typique est 0.8V. Régler dans l'enregistrement 0x23, Étape=6.25mV | 0.792 | 0.8 | 0.808 | V |
| Charger la réponse transitoire L=470nH, Cout=44uF. | Vdrop10 | 0.3A à 3A, 0.5A/uS, Vout=0.8V |  | 22 |  | mV |
| Courant de sortie nominal | 1max10 |  | 3 |  |  | A |
| Fréquence de commutation en mode CCM (Vin=3.8V,Vout=1.5V) | Fsw10 | Vin-Vout&gt;1.5V | 1.89 | 2.1 | 2.31 | MHz |
| Efficacité de conversion (Vin=4.2V,Vout=0.8V) |  | Iout=3A Iout=1A Iout=0,25A |  | 65 82 81 |  | % |
| NLDO1 |  |  |  |  |  |  |
| Plage de tension d'alimentation d'entrée | Vcc13 | VCCA-NLDO19&gt;1.5V | 0.6 |  | 5.5 | V |
| Précision de la tension de sortie @ toutes les charges @ toutes les plages de tension d'entrée | Vnldo1 | 0.5V~3.4V par I2C / SPI programmé. Typique est 1V. Régler dans l'enregistrement 0x43, Étape=12.5mV . | 0.99 | 1 | 1.01 | V |
| Courant de sortie nominal | 1 maximum | Vcc13-Vnldo1&gt;0.2V | 300 |  |  | mA |
| Nombre de personnes ayant un emploi |  | Vin rms=200mV |  | 65 |  | dB |
| PSRR@ 10KHz |  | Vin rms=200mV |  | 60 |  | dB |
| NLDO2 |  |  |  |  |  |  |
| Plage de tension d'alimentation d'entrée | Vcc13 | VCCA-NLDO29&gt;1.5V | 0.6 |  | 5.5 | V |
| Précision de la tension de sortie @ toutes les charges @ toutes les plages de tension d'entrée | Voir aussi le chapitre 2 du présent Rapport. | 0.5V~3.4V par I2C SPI programmé. Typique est 1.8V. Ajuster dans l'enregistrement 0x44, Étape=12.5mV | 0.99 | 1 | 1.01 | V |
| Courant de sortie nominal | Imaxl2 | Vcc13-Vndo2&gt;0.2V | 300 |  |  | mA |
| Nombre de personnes ayant un emploi |  | Vin rms=200mV |  | 65 |  | dB |
| PSRR@ 10KHz |  | Vin rms=200mV |  | 60 |  | dB |
| NLDO3 |  |  |  |  |  |  |
| Plage de tension d'alimentation d'entrée | Vcc13 | VCCA-NLDO39&gt;1.5V | 0.6 |  | 5.5 | V |
| Précision de la tension de sortie @ toutes les charges @ toutes les plages de tension d'entrée | Vnldo3 | 0.5V~3.4V par I2C /SPI programmé. Typique est 1V. Ajuster dans l'enregistrement 0x45, Étape=12.5mV | 0.99 | 1 | 1.01 | V |
| Courant de sortie nominal | IGmaxl3 | Vcc13-Vnldo3&gt;0.2V | 500 |  |  | mA |
| Nombre de personnes ayant un emploi |  | Vin rms=200mV |  | 65 |  | dB |
| PSRR@ 10KHz |  | Vin rms=200mV |  | 60 |  | dB |
| NLDO4 |  |  |  |  |  |  |
| Plage de tension d'alimentation d'entrée | Vcc14 | VCCA-NLDO49&gt;1.5V | 0.6 |  | 5.5 | V |
| Précision de la tension de sortie @ toutes les charges @ toutes les plages de tension d'entrée | Vnldo4 | 0.5V~3.4V par I2C /SPI programmé. Typique est 1V. Ajuster dans l'enregistrement 0x46, Étape=12.5mV | 0.99 | 1 | 1.01 | V |
| Courant de sortie nominal | Œufs | Vcc14-Vnldo4&gt;0.2V | 500 |  |  | mA |
| Nombre de personnes ayant un emploi |  | Vin rms=200mV |  | 65 |  | dB |
| PSRR@ 10KHz |  | Vin rms=200mV |  | 60 |  | dB |
| NLDO5 |  |  |  |  |  |  |
| Plage de tension d'alimentation d'entrée | Vcc14 | VCCA-NLDO59&gt;1.5V | 0.6 |  | 5.5 | V |
| Précision de la tension de sortie @ toutes les charges @ toutes les plages de tension d'entrée | Vnldo5 | 0.5V~3.4V par I2C /SPI programmé. Typique est 3V. Régler dans l'enregistrement 0x47, Étape=12.5mV | 0.99 | 1 | 1.01 | V |
| Courant de sortie nominal | Imaxl5 | Vcc14-Vndo5&gt;0.2V | 300 |  |  | mA |
| Nombre de personnes ayant un emploi |  | Vin rms=200mV |  | 65 |  | dB |
| PSRR@ 10KHz |  | Vin rms=200mV |  | 60 |  | dB |
| PLDO1 |  |  |  |  |  |  |
| Plage de tension d'alimentation d'entrée | Vcc11 |  | 1.9 |  | 5.5 | V |
| Précision de la tension de sortie @ toutes les charges @ toutes les plages de tension d'entrée | Vpldo1 | 0.5V~3.4V par I2C /SPI programmé. Typique est 3V. Ajuster dans l'enregistrement 0x4E, Étape=12.5mV | 0.99 | 1 | 1.01 | V |
| Courant de sortie nominal | 1 maximum | Vcc11-Vpldo1&gt;0.2V VCC11≥2.0V | 500 |  |  | mA |
|  |  | Vcc11-Vpldo1&gt;0.1V | 250 |  |  | mA |
| Nombre de personnes ayant un emploi |  | Vin rms=200mV |  | 65 |  | dB |
| PSRR@ 10KHz |  | Vin rms=200mV |  | 60 |  | dB |
| PLDO2 |  |  |  |  |  |  |
| Plage de tension d'alimentation d'entrée | Vcc11 |  | 1.9 |  | 5.5 | V |
| Précision de la tension de sortie @ toutes les charges @ toutes les plages de tension d'entrée | Vpldo2 | 0.5V~3.4V par I2C /SPI programmé. Typique est 2.8V. Ajuster dans l'enregistrement 0x4F, Étape=12.5mV | 0.99 | 1 | 1.01 | V |
| Courant de sortie nominal | Imaxl2 | Vcc11-Vpldo2&gt;0.2V, VCC11>=2.0V | 300 |  |  | mA |
|  |  | Vcc11-Vpldo2&gt;0.1V | 150 |  |  | mA |
| Nombre de personnes ayant un emploi |  | Vin rms=200mV |  | 65 |  | dB |
| PSRR@ 10KHz |  | Vin rms=200mV |  | 60 |  | dB |
| PLDO3 |  |  |  |  |  |  |
| Plage de tension d'alimentation d'entrée | Vcc11 |  | 1.9 |  | 5.5 | V |
| Précision de la tension de sortie @ toutes les charges @ toutes les plages de tension d'entrée | Vpldo3 | 0.5V~3.4V par I2C /SPI programmé. Typique est 1.8V. Régler dans l'enregistrement 0x50, Étape=12.5mV | 0.99 | 1 | 1.01 | V |
| Courant de sortie nominal | IGmaxl3 | Vcc11-Vpldo3&gt;0.2V, VCC11≥2.0V | 300 |  |  | mA |
|  |  | Vcc11-Vpldo3&gt;0.1V | 150 |  |  | mA |
| Nombre de personnes ayant un emploi |  | Vin rms=200mV |  | 65 |  | dB |
| PSRR@ 10KHz |  | Vin rms=200mV |  | 60 |  | dB |
| PLDO4 |  |  |  |  |  |  |
| Plage de tension d'alimentation d'entrée | Vcc12 |  | 1.9 |  | 5.5 | V |
| Précision de la tension de sortie @ toutes les charges @ toutes les plages de tension d'entrée | Vpldo4 | 0.5V~3.4V par I2C /SPI programmé. Typique est 1.5V. Ajuster dans l'enregistrement 0x51, Étape=12.5mV | 0.99 | 1 | 1.01 | V |
| Courant de sortie nominal | Œufs | Vcc12-Vpldo4&gt;0.2V, Vcc12&gt;2.0 | 500 |  |  | mA |
|  |  | Vcc12-Vpldo4&gt;0.1V | 250 |  |  | mA |
| Nombre de personnes ayant un emploi |  | Vin rms=200mV |  | 65 |  | dB |
| PSRR@ 10KHz |  | Vin rms=200mV |  | 60 |  | dB |
| PLDO5 |  |  |  |  |  |  |
| Plage de tension d'alimentation d'entrée | Vcc12 |  | 1.9 |  | 5.5 | V |
| Précision de la tension de sortie @ toutes les charges @ toutes les plages de tension d'entrée | Vpldo5 | 0.5V~3.4V par I2C /SPI programmé. Typique est 1.8V. Ajuster dans l'enregistrement 0x52, Étape=12.5mV | 0.99 | 1 | 1.01 | V |
| Courant de sortie nominal | Imaxl5 | Vcc12-Vpldo5&gt;0.2V VCC12≥2.0V | 300 |  |  | mA |
|  |  | Vcc12-Vpldo5&gt;0.1V | 150 |  |  | mA |
| Nombre de personnes ayant un emploi |  | Vin rms=200mV |  | 65 |  | dB |
| PSRR@ 10KHz |  | Vin rms=200mV |  | 60 |  | dB |
| VCCIO |  |  |  |  |  |  |
| Plage de tension d'alimentation d'entrée[1] | VccA |  | 2.0 |  | 5.5 | V |
| Précision de la tension de sortie @ toutes les charges @ toutes les plages de tension d'entrée | Vccio | 0.5V~3.4V par I2C /SPI programmé. Typique est 1.8V. Ajuster dans l'enregistrement 0x53, Étape=12.5mV | 1.782 | 1.8 | 1.818 | V |
| Courant de sortie nominal | 1maxl6 | VccA-Vccio&gt;0.2V | 300 |  |  | mA |
| Nombre de personnes ayant un emploi |  | Vin rms=200mV |  | 65 |  | dB |
| PSRR@ 10KHz |  | Vin rms=200mV |  | 60 |  | dB |

## 4.1.1–4.1.2 Machine d'État et alimentation électrique {#411412-state-machine-and-power-on}

La machine d'État a des états OFF, ACTIVE et SLEEP, avec une alimentation en marche/dépressive, réinitialisant et des transitions d'entrée/sortie du sommeil. Trois méthodes d'alimentation : (1) Avec VCCA,VCC1,VCC2 au-dessus de VB_OK, maintenez PWRON bas pour500/20ms, programmable sur I2C/SPI. Les canaux commencent à des tensions par défaut dans la séquence prédéfinie avec des intervalles de 1ms. RESETB devient élevé après que tous les rails soient stables. T1 vérifie l'approvisionnement externe;3.5ms<T1<100ms is shown, and requirements must be met within100ms. The diagram also shows10ms and≤16ms intervals. (2) With those supplies above VB_OK, VDC high for more than2ms powers on; the same T1 requirement applies. (3) With0x5F<7>=0, OVP/UVLO déclenche un redémarrage automatique après une panne activée; le démarrage se termine après la détection de la tension normale du système.

![Fig.4-1 Calendrier de l'État/de la puissance](/docs/rockchip-rk806-datasheet/images/figure-4-1.webp)

Fig.4-1 Calendrier d'entrée en vigueur de l'accord — original anglais, Rev1.3, page 25 du PDF.

![Fig.4-2 État/régime de mise en puissance](/docs/rockchip-rk806-datasheet/images/figure-4-2.webp)

Fig.4-2 Horaire de l'état/de la puissance — original anglais, Rev1.3, page 25 du PDF.

![Fig.4-3 Calendrier de l'État/de la puissance](/docs/rockchip-rk806-datasheet/images/figure-4-3.webp)

Fig.4-3 Horaire des séances d'information par État/pouvoir — original anglais, Rev1.3, page 26 du PDF.

## 4.1.3 Réduction de la puissance {#413-power-down}

Sept méthodes d'arrêt en ON ou en SLEEP : (1)0x76<6>=0 et PWRON faible pour les 6/8/10/12 (débloquement programmable I2C). RESETB est faible, puis les canaux après1ms se sont arrêtés dans la séquence configurée; la figure montre l'espacement1ms et6ms avant EXT_EN. (2)Write0x72<0>=1, même séquence. (3)Avec0x5F<7>=1, tout VCCA/VCC1/VCC2 inférieur à VB_UV (typ.2.7V) ou supérieur à VB_OV (typ.6.0V) tire SYNC bas et s'éteint immédiatement. (4)Avec0x5E<3>=0, L'une quelconque de ces fournitures inférieures à VB_LO (typ.3.2V) pour1ms s'arrête avec la séquence de méthode1. (5)PWRCTRLn_FUN=010 et PWRCTRLn (polarité programmable), même séquence. (6)Température au-dessus de TSD (typ.140°C), même séquence. (7)Avec0x5F<7>=0, toute alimentation sous surveillance inférieure à VB_UV ou supérieure à VB_OV s'éteint immédiatement; la source indique également la séquence de la méthode1, et les deux descriptions sont conservées.

![Fig.4-4 Horaire d'arrêt du FERP](/docs/rockchip-rk806-datasheet/images/figure-4-4.webp)

Fig.4-4 Horaire d'arrêt du FBFR — original anglais, Rev1.3, page 26 au format PDF.

## 4.1.4 Réinitialisation {#414-reset}

La source indique quatre méthodes de réinitialisation, mais la liste 50.0x72<7:6>=00 signifie le redémarrage du PMIC;01 signifie le réinitialisation du registre, la restauration de tous les canaux par défaut. En ON/SLEEP: (1)0x76<6>=1 et PWRON low6/8/10/12s redémarre; débonflage est configurable I2C/SPI. La forme d'onde montre les intervalles de canal1ms et244ms. (2)PWRCTRLn_FUN=011 et PWRCTRLn actif, polarité définie par PWRCTRLn_POL, redémarre avec la même séquence. (3)Pulling RESETB redémarre immédiatement, même séquence. (4)WDT active avec0x73<4:3>=11 redémarre, même séquence. (5)Writing0x72<7:5>=001 redémarre, même séquence.

![Fig.4-5 Calendrier de redémarrage du PWRON](/docs/rockchip-rk806-datasheet/images/figure-4-5.webp)

Fig.4-5 Calendrier de redémarrage du PWRON — original anglais, Rev1.3, page 27 au format PDF.

## 4.1.5-4.1.6 Séquences de puissance et sommeil {#415416-power-sequences-and-sleep}

Les tableaux de séquence de puissance suivants distinguent le maître RK806-1, le maître/esclave RK806-2 et le maître RK806-3. La presse courte PWRON est 20ms. Notes[1][2][3]: OTP peut modifier les tensions par défaut n'importe où dans 0.5–3.4V et l'ordre de démarrage. BUCK1/2/5/6/9 peut utiliser des résistances de rétroaction externes pour des valeurs personnalisées. Après le démarrage, enregistre l'ordre d'arrêt de la série B2–C3. Pour SLEEP, définissez PWRCTRLn_FUN=001 et activez PWRCTRLn selon PWRCTRLn_POL. Le sommeil réduit la dissipation;0x0D=FF,0x0C=FF et0x61<1>=1 réduisent encore le courant quiescent.

### RK806-1(maître) {#rk806-1master}

| Chaîne | Plage de sortie | Courant maximal | Tension par défaut | Séquence de démarrage |
| --- | --- | --- | --- | --- |
| BUCK1 | 0.5V-3.4V | 6.5A | 0.75V | 5 |
| BUCK2 | 0.5V-3.4V | 5A | 0.75V | 3 |
| BUCK3 | 0.5V-3.4V | 5A | 0.75V | 2 |
| BUCK4 | 0.5V-3.4V | 5A | 0.75V | 5 |
| BUCK5 | 0.5V-3.4V | 3A | 0.85V | 2 |
| BUCK6 | X(résistance divisée externe) ou 0.5V-3.4v (résistance divisée interne) | 3A | 0.5V | 4 |
| BUCK7 | 0.5V-3.4V | 3A | 2.0V | 1 |
| BUCK8 | 0.5V-3.4V | 3A | 3.3V | 6 |
| BUCK9 | X(résistance divisée externe) ou 0.5V-3.4v (résistance divisée interne) | 3A | 0.5V | 6 |
| BUCK10 | 0.5V-3.4V | 3A | 1.8V | 3 |
| NLDO1 | 0.5V-3.4V | 300mA | 0.75V | 2 |
| NLDO2 | 0.5V-3.4V | 300mA | 0.85V | 2 |
| NLDO3 | 0.5V-3.4V | 500mA | 0.75V | 2 |
| NLDO4 | 0.5V-3.4V | 500mA | 0.85V | 2 |
| NLDO5 | 0.5V-3.4V | 300mA | 0.75V | 2 |
| PLDO1 | 0.5V-3.4V | 500mA | 1.8V | 3 |
| PLDO2 | 0.5V-3.4V | 300mA | 1.8V | 3 |
| PLDO3 | 0.5V-3.4V | 300mA | 1.2V | 4 |
| PLDO4 | 0.5V-3.4V | 500mA | 3.3V | 6 |
| PLDO5 | 0.5V-3.4V | 300mA | 3.3V | 6 |
| PLDO6 | 0.5V-3.4V | 300mA | 1.8V | 3 |
| VB_OK | 2.8V-3.6V | x | 2.8V | x |
| RESETB | x | x | x | 11 |

### RK806-2(maître) {#rk806-2master}

| Chaîne | Plage de sortie | Courant maximal | Tension par défaut | Séquence de démarrage |
| --- | --- | --- | --- | --- |
| BUCK1 | 0.5V-3.4V | 6.5A | 0.75V | 7 |
| BUCK2 | 0.5V-3.4V | 5A | 0.75V | 7 |
| BUCK3 | 0.5V-3.4V | 5A | 0.75V | 2 |
| BUCK4 | 0.5V-3.4V | 5A | 0.75V | 7 |
| BUCK5 | 0.5V-3.4V | 3A | 0.75V | 7 |
| BUCK6 | 0.5V-3.4V | 3A | 0.75V | 7 |
| BUCK7 | 0.5V-3.4V | 3A | 2.0V | 1 |
| BUCK8 | 0.5V-3.4V | 3A | 0.75V | 7 |
| BUCK9 | X(résistance divisée externe) ou 0.5V-3.4v (résistance divisée interne) | 3A | 0.5V | 4 |
| BUCK10 | 0.5V-3.4V | 3A | 1.10V | 1 |
| NLDO1 | 0.5V-3.4V | 300mA | 0.75V | 2 |
| NLDO2 | 0.5V-3.4V | 300mA | 0.90V | 5 |
| NLDO3 | 0.5V-3.4V | 500mA | 0.75V | 2 |
| NLDO4 | 0.5V-3.4V | 500mA | 0.75V | 2 |
| NLDO5 | 0.5V-3.4V | 300mA | 0.85V | 2 |
| PLDO1 | 0.5V-3.4V | 500mA | 1.80V | 3 |
| PLDO2 | 0.5V-3.4V | 300mA | 1.80V | 3 |
| PLDO3 | 0.5V-3.4V | 300mA | 1.80V | 3 |
| PLDO4 | 0.5V-3.4V | 500mA | 3.30V | 6 |
| PLDO5 | 0.5V-3.4V | 300mA | 3.30V | 6 |
| PLDO6 | 0.5V-3.4V | 300mA | 1.80V | 3 |
| VB_OK | 2.8V-3.6V | x | 2.8V | x |
| RESETB | x | x | x | 20 |

### RK806-2(esclave) {#rk806-2slave}

| Chaîne | Plage de sortie | Courant maximal | Tension par défaut | Séquence de démarrage |
| --- | --- | --- | --- | --- |
| BUCK1 | 0.5V-3.4V | 6.5A | 0.75V | 9 |
| BUCK2 | 0.5V-3.4V | 5A | 0.75V | 9 |
| BUCK3 | 0.5V-3.4V | 5A | 0.75V | 8 |
| BUCK4 | 0.5V-3.4V | 5A | 3.30V | 6 |
| BUCK5 | 0.5V-3.4V | 3A | 0.75V | 9 |
| BUCK6 | 0.5V-3.4V | 3A | 0.75V | 9 |
| BUCK7 | 0.5V-3.4V | 3A | 1.80V | 3 |
| BUCK8 | 0.5V-3.4V | 3A | 0.75V | 8 |
| BUCK9 | X(résistance divisée externe) ou 0.5V-3.4v (résistance divisée interne) | 3A | 0.5V | 6 |
| BUCK10 | 0.5V-3.4V | 3A | 0.85V | 2 |
| NLDO1 | 0.5V-3.4V | 300mA | 0.75V | 2 |
| NLDO2 | 0.5V-3.4V | 300mA | 0.85V | 2 |
| NLDO3 | 0.5V-3.4V | 500mA | 0.85V | 2 |
| NLDO4 | 0.5V-3.4V | 500mA | 0.50V | OFF |
| NLDO5 | 0.5V-3.4V | 300mA | 1.20V | 4 |
| PLDO1 | 0.5V-3.4V | 500mA | 0.50V | OFF |
| PLDO2 | 0.5V-3.4V | 300mA | 1.80V | 3 |
| PLDO3 | 0.5V-3.4V | 300mA | 1.80V | 3 |
| PLDO4 | 0.5V-3.4V | 500mA | 3.30V | 6 |
| PLDO5 | 0.5V-3.4V | 300mA | 2.80V | OFF |
| PLDO6 | 0.5V-3.4V | 300mA | 1.80V | 3 |
| VB_OK | 2.8V-3.6V | x | 2.8V | x |
| RESETB | x | x | x | 20 |

### RK806-3(maître) {#rk806-3master}

| Chaîne | Plage de sortie | Courant maximal | Tension par défaut | Séquence de démarrage |
| --- | --- | --- | --- | --- |
| BUCK1 | X(résistance divisée externe) ou 0.5V-3.4v (résistance divisée interne) | 6.5A | X | 40 |
| BUCK2 | X(résistance divisée externe) ou 0.5V-3.4v (résistance divisée interne) | 5A | X | 40 |
| BUCK3 | 0.5V-3.4V | 5A | 0.8V | 0 |
| BUCK4 | 0.5V-3.4V | 5A | 0.8V | 5 |
| BUCK5 | 0.5V-3.4V | 3A | 0.8V | 40 |
| BUCK6 | 0.5V-3.4V | 3A | 0.8V | 45 |
| BUCK7 | 0.5V-3.4V | 3A | 2.0V | 5 |
| BUCK8 | 0.5V-3.4V | 3A | 1.0V | 5 |
| BUCK9 | 0.5V-3.4V | 3A | 1.8V | 45 |
| BUCK10 | 0.5V-3.4V | 3A | 1.8V | 10 |
| NLDO1 | 0.5V-3.4V | 300mA | 0.8V | 40 |
| NLDO2 | 0.5V-3.4V | 300mA | 0.8V | 15 |
| NLDO3 | 0.5V-3.4V | 500mA | 0.8V | 25 |
| NLDO4 | 0.5V-3.4V | 500mA | 1.8V | 20 |
| NLDO5 | 0.5V-3.4V | 300mA | 1.8V | 43 |
| PLDO1 | 0.5V-3.4V | 500mA | 1.8V | 30 |
| PLDO2 | 0.5V-3.4V | 300mA | 1.8V | 35 |
| PLDO3 | 0.5V-3.4V | 300mA | 1.8V | 35 |
| PLDO4 | 0.5V-3.4V | 500mA | 1.8V | 43 |
| PLDO5 | 0.5V-3.4V | 300mA | 1.8V | 55 |
| PLDO6 | 0.5V-3.4V | 300mA | 3.3V | 55 |
| VB_OK | 2.8V-3.6V | x | 2.8V | x |
| RESETB | x | x | x | 63 |

## 4.1.7 Coopération maître/esclave {#417-masterslave-cooperation}

Deux appareils RK806 peuvent coopérer en tant que maître/esclave. Au début, EXT_EN attaché à VCCA sélectionne esclave; flottant ou résistant-puldé-sélectionne maître. Connectez les deux broches SYNC_CLK et les deux broches SYNC. Master fournit l'horloge esclave sur SYNC_CLK; les impulsions SYNC synchronisent le démarrage, l'arrêt, la remise à zéro et les transitions de puissance. Connectez la paire PWRON et la paire RESETB respectivement pour la remise en marche du bouton et de l'extérieur. Les broches VDC peuvent être jointes ou connecter l'esclave VDC au maître EXT_EN. Si les IO hôtes sont insuffisants, des pins INT peuvent également être joints ; le logiciel lit les ensembles de registres respectifs pour distinguer les sources d'interruption.

## 4.1.8 I2C et SPI {#418-i2c-and-spi}

Les adresses Master/Slave bus sont 0x23/0x25 (la source les appelle adresses de registre). Au début, CS attachait à VCCA sélectionne I2C; sinon SPI. VCCIO doit dépasser1.62V et ne doit pas être désactivé en veille. SPI par défaut vers3-wire. Pour utiliser le fil4, l'initialisation de l'hôte définit E8<2>=1; la broche de SO esclave doit être configurée avec E9<5>=1. Les données sont préparées sur le bord de chute CLK et verrouillées alors que CLK est élevé. Horloge maximale20MHz. MISO peut servir en mode SLEEP3 seulement en 3 fils ; rejoindre l'hôte MOSI/MISO, échangeant des données via le MOS PRIC. Après avoir envoyé les données SPI, envoyez deux octets fictifs supplémentaires. Les règles détaillées de la forme d'onde CRC ci-dessous précisent séparément le nombre de paquets fictifs.

| Signal | Symbole | Paramètre | Min. | Typique | Max. | Unité |
| --- | --- | --- | --- | --- | --- | --- |
| CLK | C'est vrai. | Fréquence de l'horloge | — | — | 20 | MHz |
| CLK | th_sclk | Horloge haute heure | 5 | 25 | — | ns |
| CLK | tl_sclk | Heure basse | 5 | 25 | — | ns |
| CS | tsu_cs | Configuration d'entrée CS | 10 | — | — | ns |
| CS | thold_cs | Prise en main de la CS | 20 | — | — | ns |
| MOSI | tsu_mosi | Configuration de l'entrée des données | 2 | — | — | ns |
| MOSI | thold_mosi | Prise de données | 2 | — | — | ns |
| MISO | tod_miso | Horloge basse à sortie valide | — | 20 | 23 | ns |

## 4.1.9 Format de commande SPI {#419-spi-command-format}

Chaque transfert commence par CMD, REG_L et REG_H. CMD contient R/W[7] (0 lecture, 1 écriture), CRC_EN[6] (1 désactivé, 0 désactivé), Len[3:0]. Avec CRC, Len=n−1, maximum16 octets de données; l'hôte/esclave envoie CRC à la position Len+1. Sans CRC, Len est ignoré et les adresses de registre d'esclaves augmentent entre 0 et 255. REG_L est bits d'adresse7:0; REG_H est bits15:8 mais RK806 ignore comme0. Pendant le fil REG_H in3 lit l'hôte commute MO pour l'entrée afin d'éviter toute dispute à mesure que l'esclave SI devient SO; les deux côtés sont des entrées et les forces de l'esclave reçu les données à0. CRC polynôme est X8+X4+X+1, initial0x00. La première explication indique REG_L=REG_H=0 pendant le calcul CRC; la définition ultérieure inclut REG_L, REG_H et les données. Ces déclarations de source sont conservées, et non réconciliées silencieusement. CRC écrit nécessitent un octet de mannequin CRC_CLK_DATA supplémentaire après CRC pour le calcul interne/transport; d'autres horloges non reconnues après ces 8 bits font que CRC_ERR et RK806 arrêtent de fonctionner. Le CRC ne demande pas d'octet fictif; les horloges au-delà du CRC ne produisent aucune réponse ou données non valides. Formes d'onde: écriture unique non-CRC incréments l'adresse après8 horloges indépendamment de Len; écriture CRC unique ajoute Dummy1; écriture CRC multioctets envoie au moins un paquet fictif pour ..8 octets et deux pour .8 octets. Le CRC à quatre fils lit les données de retour et le CRC sur MISO. Les lectures CRC à trois fils incluent l'intervalle REG_H vide avec force0. Non-CRC lit automatiquement l'adresse toutes les 8 horloges. Ces comptes de paquets détaillés coexistent avec la déclaration à deux octets en4.18.

![Forme d'onde SPI: spi-command](/docs/rockchip-rk806-datasheet/images/figure-spi-command.webp)

Formulaire d'onde SPI: spi-command — original anglais, Rev1.3, page 33 du PDF.

![Forme d'onde SPI: spi-write-no-crc](/docs/rockchip-rk806-datasheet/images/figure-spi-write-no-crc.webp)

Formulaire d'onde SPI: spi-write-no-crc — original anglais, Rev1.3, PDF page 34.

![Forme d'onde SPI: spi-write-crc](/docs/rockchip-rk806-datasheet/images/figure-spi-write-crc.webp)

Formulaire d'onde SPI: spi-write-crc — original anglais, Rev1.3, page PDF 34.

![Forme d'onde SPI: spi-write-multi-crc](/docs/rockchip-rk806-datasheet/images/figure-spi-write-multi-crc.webp)

Formulaire d'onde SPI: spi-write-multi-crc — original anglais, Rev1.3, page PDF 34.

![Forme d'onde SPI: spi-read-quatre-fils](/docs/rockchip-rk806-datasheet/images/figure-spi-read-four-wire.webp)

Forme d'onde SPI: spi-read-four-wire — original anglais, Rev1.3, PDF page 34.

![Forme d'onde SPI: spi-read-trois-fils](/docs/rockchip-rk806-datasheet/images/figure-spi-read-three-wire.webp)

Forme d'onde de l'IPS: spi-read-treize-wire — original anglais, Rev1.3, page PDF 35.

![Forme d'onde SPI: spi-read-no-crc](/docs/rockchip-rk806-datasheet/images/figure-spi-read-no-crc.webp)

Formulaire d'onde SPI: spi-read-no-crc — original anglais, Rev1.3, page PDF 35.

## 4.2.1 Convertisseurs Buck {#421-buck-converters}

Dix convertisseurs de billets synchrones offrent jusqu'à 6,5A,5A ou3A. Le contrôle constant à temps amélioré (COT) améliore la réponse transitoire; le commutation 2MHz et l'architecture de contrôle réduisent les exigences d'induction/de capacité externes. DVS permet des rampes de tension linéaires et progressives pendant le fonctionnement. La protection comprend la protection en court-circuit. L'exemple source utilise BUCK1 à Vout=0.8V,Vin=5V,L=0,22uH,Cout=66uF,load0.065→6,5A,slew3A/uS en utilisant une transition MOSFET; la traînée à charge ascendante est d'environ 38mV. D'autres dollars partagent l'architecture. Le tableau électrique spécifie séparément0.65→6.5A et1A/uS; ce sont des conditions de source différentes, et non des résultats d'essai ArmSoM. Les figures originales suivantes conservent les transitoires et les courbes d'efficacité ascendantes/réduites avec leurs conditions tracées.

![Fig.4-6 Charge transitoire BUCK1](/docs/rockchip-rk806-datasheet/images/figure-4-6.webp)

Fig.4-6 BUCK1 charge transitoire — Original anglais, Rev1.3, page PDF 35.

![Fig.4-7 Charge transitoire BUCK1](/docs/rockchip-rk806-datasheet/images/figure-4-7.webp)

Fig.4-7 BUCK1 charge transitoire — Original anglais, Rev1.3, page 36.

![Figure 4-8 Efficacité BUCK1](/docs/rockchip-rk806-datasheet/images/figure-4-8.webp)

Figure 4-8 Efficacité BUCK1 — Original anglais, Rev1.3, page 36.

![Figure 4-9 Efficacité BUCK2](/docs/rockchip-rk806-datasheet/images/figure-4-9.webp)

Figure 4-9 Efficacité BUCK2 — Original anglais, Rev1.3, page 36.

![Figure 4-10 Efficacité BUCK3](/docs/rockchip-rk806-datasheet/images/figure-4-10.webp)

Figure 4-10 Efficacité BUCK3 — Original anglais, Rev1.3, page PDF 37.

![Figure 4-11 Efficacité BUCK4](/docs/rockchip-rk806-datasheet/images/figure-4-11.webp)

Fig.4-11 Efficacité BUCK4 — Original anglais, Rev1.3, page PDF 37.

![Figure 4-12 Efficacité BUCK5](/docs/rockchip-rk806-datasheet/images/figure-4-12.webp)

Fig.4-12 Efficacité BUCK5 — Original anglais, Rev1.3, page PDF 37.

![Figure 4-13 Efficacité BUCK6](/docs/rockchip-rk806-datasheet/images/figure-4-13.webp)

Fig.4-13 Efficacité BUCK6 — Original anglais, Rev1.3, page 38 du PDF.

![Figure 4-14 Efficacité BUCK7](/docs/rockchip-rk806-datasheet/images/figure-4-14.webp)

Fig.4-14 Efficacité BUCK7 — Original anglais, Rev1.3, page 38 du PDF.

![Figure 4-15 Efficacité BUCK8](/docs/rockchip-rk806-datasheet/images/figure-4-15.webp)

Fig.4-15 Efficacité BUCK8 — Original anglais, Rev1.3, page 38 du PDF.

![Figure 4-16 Efficacité BUCK9](/docs/rockchip-rk806-datasheet/images/figure-4-16.webp)

Fig.4-16 Efficacité BUCK9 — Original anglais, Rev1.3, page 39.

![Figure 4-17 Efficacité BUCK10](/docs/rockchip-rk806-datasheet/images/figure-4-17.webp)

Figure 4-17 Efficacité BUCK10 — Original anglais, Rev1.3, page 39.

## 4.2.2 OBLIGATIONS {#422-ldos}

Les courbes de test d'efficacité utilisent des tensions de sortie par défaut (état des blocs0.8V), comparant l'entrée 5500/4200/3000mV en mode PFM. RK806 intègre cinq NLDO : NLDO3/4 jusqu'à 500mA, NLDO1/2/5 jusqu'à 300mA ; six PLDO incluent PLDO1/4 jusqu'à 500mA. Ce paragraphe énumère PLDO2/3/VCCIO à 300mA mais omet PLDO5; la fonctionnalité et les tables électriques spécifient également PLDO5 à 300mA. Tous les canaux LDO peuvent utiliser la capacité de sortie 1.0uF pour réduire les coûts. La tension de sortie et d'autres paramètres pour différents modes sont réglables par I2C/SPI.

## 5.1 Résumé du registre {#51-register-summary}

| Nom | Décalage | Taille | Valeur de remise | Descriptif |
| --- | --- | --- | --- | --- |
| POWER_EN0 | 0x0000 | B | OTP |  |
| POWER_EN1 | 0x0001 | B | OTP |  |
| POWER_EN2 | 0x0002 | B | OTP |  |
| POWER_EN3 | 0x0003 | B | OTP |  |
| POWER_EN4 | 0x0004 | B | OTP |  |
| POWER_EN5 | 0x0005 | B | OTP |  |
| POWER_SLP_EN0 | 0x0006 | B | OTP |  |
| POWER_SLP_EN1 | 0x0007 | B | OTP |  |
| POWER_SLP_EN2 | 0x0008 | B | OTP |  |
| POWER_DISCHRG_EN0 | 0x0009 | B | 0xff |  |
| POWER_DISCHRG_EN1 | 0x000a | B | 0xdf |  |
| POWER_DISCHRG_EN2 | 0x000b | B | 0x3f |  |
| BUCK_FB_CONFIG | 0x000c | B | 0x01 |  |
| SLP_LP_CONFIG | 0x000d | B | 0x00 |  |
| POWER_FPWM_EN0 | 0x000e | B | 0x00 |  |
| POWER_FPWM_EN1 | 0x000f | B | 0x00 |  |
| BUCK1_CONFIG | 0x0010 | B | 0x64 |  |
| BUCK2_CONFIG | 0x0011 | B | 0x64 |  |
| BUCK3_CONFIG | 0x0012 | B | 0x64 |  |
| BUCK4_CONFIG | 0x0013 | B | 0x64 |  |
| BUCK5_CONFIG | 0x0014 | B | 0x64 |  |
| BUCK6_CONFIG | 0x0015 | B | 0x64 |  |
| BUCK7_CONFIG | 0x0016 | B | 0x64 |  |
| BUCK8_CONFIG | 0x0017 | B | 0x64 |  |
| BUCK9_CONFIG | 0x0018 | B | 0x64 |  |
| BUCK10_CONFIG | 0x0019 | B | 0x64 |  |
| BUCK1_ON_VSEL | 0x001a | B | OTP |  |
| BUCK2_ON_VSEL | 0x001b | B | OTP |  |
| BUCK3_ON_VSEL | 0x001c | B | OTP |  |
| BUCK4_ON_VSEL | 0x001d | B | OTP |  |
| BUCK5_ON_VSEL | 0x001e | B | OTP |  |
| BUCK6_ON_VSEL | 0x001f | B | OTP |  |
| BUCK7_ON_VSEL | 0x0020 | B | OTP |  |
| BUCK8_ON_VSEL | 0x0021 | B | OTP |  |
| BUCK9_ON_VSEL | 0x0022 | B | OTP |  |
| BUCK10_ON_VSEL | 0x0023 | B | OTP |  |
| BUCK1_SLP_VSEL | 0x0024 | B | OTP |  |
| BUCK2_SLP_VSEL | 0x0025 | B | OTP |  |
| BUCK3_SLP_VSEL | 0x0026 | B | OTP |  |
| BUCK4_SLP_VSEL | 0x0027 | B | OTP |  |
| BUCK5_SLP_VSEL | 0x0028 | B | OTP |  |
| BUCK6_SLP_VSEL | 0x0029 | B | OTP |  |
| BUCK7_SLP_VSEL | 0x002a | B | OTP |  |
| BUCK8_SLP_VSEL | 0x002b | B | OTP |  |
| BUCK9_SLP_VSEL | 0x002c | B | OTP |  |
| BUCK10_SLP_VSEL | 0x002d | B | OTP |  |
| BUCK_DEBUG13 | 0x003c | B | 0x44 |  |
| BUCK_DEBUG14 | 0x003d | B | 0x44 |  |
| BUCK_DEBUG15 | 0x003e | B | 0x44 |  |
| BUCK_DEBUG16 | 0x003f | B | 0x44 |  |
| BUCK_DEBUG17 | 0x0040 | B | 0x44 |  |
| NLDO_IMAX | 0x0042 | B | 0x00 |  |
| NLDO1_ON_VSEL | 0x0043 | B | OTP |  |
| NLDO2_ON_VSEL | 0x0044 | B | OTP |  |
| NLDO3_ON_VSEL | 0x0045 | B | OTP |  |
| NLDO4_ON_VSEL | 0x0046 | B | OTP |  |
| NLDO5_ON_VSEL | 0x0047 | B | OTP |  |
| NLDO1_SLP_VSEL | 0x0048 | B | OTP |  |
| NLDO2_SLP_VSEL | 0x0049 | B | OTP |  |
| NLDO3_SLP_VSEL | 0x004a | B | OTP |  |
| NLDO4_SLP_VSEL | 0x004b | B | OTP |  |
| NLDO5_SLP_VSEL | 0x004c | B | OTP |  |
| PLDO_IMAX | 0x004d | B | 0x00 |  |
| PLDO1_ON_VSEL | 0x004e | B | OTP |  |
| PLDO2_ON_VSEL | 0x004f | B | OTP |  |
| PLDO3_ON_VSEL | 0x0050 | B | OTP |  |
| PLDO4_ON_VSEL | 0x0051 | B | OTP |  |
| PLDO5_ON_VSEL | 0x0052 | B | OTP |  |
| PLDO6_ON_VSEL | 0x0053 | B | OTP |  |
| PLDO1_SLP_VSEL | 0x0054 | B | OTP |  |
| PLDO2_SLP_VSEL | 0x0055 | B | OTP |  |
| PLDO3_SLP_VSEL | 0x0056 | B | OTP |  |
| PLDO4_SLP_VSEL | 0x0057 | B | OTP |  |
| PLDO5_SLP_VSEL | 0x0058 | B | OTP |  |
| PLDO6_SLP_VSEL | 0x0059 | B | OTP |  |
| CHIP_NAME | 0x005a | B | 0x80 |  |
| CHIP_VER | 0x005b | B | 0x62 |  |
| OTP_VER | 0x005c | B | OTP |  |
| SYS_STS | 0x005d | B | 0x00 |  |
| SYS_CFG0 | 0x005e | B | 0x0c |  |
| SYS_CFG1 | 0x005f | B | 0x00 |  |
| SYS_OPTION | 0x0061 | B | 0x00 |  |
| PWRCTRL_CONFIG0 | 0x0062 | B | 0x88 |  |
| PWRCTRL_CONFIG1 | 0x0063 | B | 0x08 |  |
| VSEL_CTR_SEL0 | 0x0064 | B | 0x00 |  |
| VSEL_CTR_SEL1 | 0x0065 | B | 0x00 |  |
| VSEL_CTR_SEL2 | 0x0066 | B | 0x00 |  |
| VSEL_CTR_SEL3 | 0x0067 | B | 0x00 |  |
| VSEL_CTR_SEL4 | 0x0068 | B | 0x00 |  |
| VSEL_CTR_SEL5 | 0x0069 | B | 0x00 |  |
| DVS_CTRL_SEL0 | 0x006a | B | 0x00 |  |
| DVS_CTRL_SEL1 | 0x006b | B | 0x00 |  |
| DVS_CTRL_SEL2 | 0x006c | B | 0x00 |  |
| DVS_CTRL_SEL3 | 0x006d | B | 0x00 |  |
| DVS_CTRL_SEL3 | 0x006e | B | 0x00 |  |
| DVS_START_CTRL | 0x0070 | B | 0x00 |  |
| PWRCTRL_GPIO | 0x0071 | B | 0x00 |  |
| SYS_CFG3 | 0x0072 | B | 0x00 |  |
| WDT_REG | 0x0073 | B | 0x00 |  |
| ON_SOURCE | 0x0074 | B | 0x00 |  |
| OFF_SOURCE | 0x0075 | B | 0x00 |  |
| PWRON_KEY | 0x0076 | B | 0x06 bit7:OTP |  |
| INT_STS0 | 0x0077 | B | 0x00 |  |
| INT_MSK0 | 0x0078 | B | 0x00 |  |
| INT_STS1 | 0x0079 | B | 0x00 |  |
| INT_MSK1 | 0x007a | B | 0x00 |  |
| GPIO_INT_CONFIG | 0x007b | B | 0x02 |  |
| DATA_REG0 | 0x007c | B | 0x00 |  |
| DATA_REG1 | 0x007d | B | 0x00 |  |
| DATA_REG2 | 0x007e | B | 0x00 |  |
| DATA_REG3 | 0x007f | B | 0x00 |  |
| DATA_REG4 | 0x0080 | B | 0x00 |  |
| DATA_REG5 | 0x0081 | B | 0x00 |  |
| DATA_REG6 | 0x0082 | B | 0x00 |  |
| DATA_REG7 | 0x0083 | B | 0x00 |  |
| DATA_REG8 | 0x0084 | B | 0x00 |  |
| DATA_REG9 | 0x0085 | B | 0x00 |  |
| DATA_REG10 | 0x0086 | B | 0x00 |  |
| DATA_REG11 | 0x0087 | B | 0x00 |  |
| DATA_REG12 | 0x0088 | B | 0x00 |  |
| DATA_REG13 | 0x0089 | B | 0x00 |  |
| DATA_REG14 | 0x008a | B | 0x00 |  |
| DATA_REG15 | 0x008b | B | 0x00 |  |
| BUCK_SEQ_REG0 | 0x00B2 | B | 0x00 |  |
| BUCK_SEQ_REG1 | 0x00B3 | B | 0x00 |  |
| BUCK_SEQ_REG2 | 0x00B4 | B | 0x00 |  |
| BUCK_SEQ_REG3 | 0x00B5 | B | 0x00 |  |
| BUCK_SEQ_REG4 | 0x00B6 | B | 0x00 |  |
| BUCK_SEQ_REG5 | 0x00B7 | B | 0x00 |  |
| BUCK_SEQ_REG6 | 0x00B8 | B | 0x00 |  |
| BUCK_SEQ_REG7 | 0x00B9 | B | 0x00 |  |
| BUCK_SEQ_REG8 | 0x00BA | B | 0x00 |  |
| BUCK_SEQ_REG9 | 0x00BB | B | 0x00 |  |
| BUCK_SEQ_REG10 | 0x00BC | B | 0x00 |  |
| BUCK_SEQ_REG11 | 0x00BD | B | 0x00 |  |
| BUCK_SEQ_REG12 | 0x00BE | B | 0x00 |  |
| BUCK_SEQ_REG13 | 0x00BF | B | 0x00 |  |
| BUCK_SEQ_REG14 | 0x00C0 | B | 0x00 |  |
| BUCK_SEQ_REG15 | 0x00C1 | B | 0x00 |  |
| BUCK_SEQ_REG16 | 0x00C2 | B | 0x00 |  |
| BUCK_SEQ_REG17 | 0x00C3 | B | 0x00 |  |
| BACKUP_REG7 | 0x00DC | B | 0x00 |  |
| BACKUP_REG6 | 0x00E6 | B | 0x00 |  |
| BACKUP_REG5 | 0x00E7 | B | 0x00 |  |
| BACKUP_REG1 | 0x00E8 | B | 0x00 |  |
| BACKUP_REG2 | 0x00E9 | B | 0x00 |  |
| BACKUP_REG3 | 0x00EA | B | 0x00 |  |
| BACKUP_REG4 | 0x00EB | B | 0x00 |  |
| BUCK_RSERVE_REG3 | 0x00FD | B | 0x00 |  |
| BUCK_RSERVE_REG4 | 0x00FE | B | 0x00 |  |

## 5.2 Description des registres {#52-register-descriptions}

Les 150 adresses suivantes reproduisent les lignes de bit-fields, les attributs et les valeurs de réinitialisation. Des incohérences de source sont conservées : certaines descriptions renvoient à un autre dollar/LDO; certaines orthographes de champ diffèrent; BUCK9 code de limite courante répétitions010; BUCK10 code de taux diffère entre les descriptions à faiblebit et à hautebit. Register0xEA omet bit2 dans l'original, confirmé visuellement; aucune définition n'est inventée. RW/R/W1C et les identifiants restent littéraux. -Decode est une référence de source, et non un tableau supplémentaire fourni dans ce PDF.

### 0x00 — POWER_EN0 {#0x00--power_en0}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK4_EN_MASK BUCK4_EN_MASK : DOIT les écrire en "1" si vous voulez changer le bit correspondant de BUCK4_EN, les bits BUCK4_EN_MASK doivent être clairs lorsque BUCK4_EN bits ont été écrits. |
| 6 | RW | 0x0 | BUCK3_EN_MASK BUCK3_EN_MASK : DOIT les écrire en "1" si vous voulez changer le bit correspondant de BUCK3_EN, les bits BUCK3_EN_MASK doivent être clairs lorsque BUCK3_EN bits ont été écrits. |
| 5 | RW | 0x0 | BUCK2_EN_MASK BUCK2_EN_MASK : DOIT les écrire en "1" si vous voulez changer le bit correspondant de BUCK2_EN, les bits BUCK2_EN_MASK doivent être clairs lorsque BUCK2_EN bits ont été écrits. |
| 4 | RW | 0x0 | BUCK1_EN_MASK BUCK1_EN_MASK : DOIT les écrire en "1" si vous voulez changer le bit correspondant de BUCK1_EN, les bits BUCK1_EN_MASK doivent être clairs lorsque BUCK1_EN bits ont été écrits. |
| 3 | RW | OTP | BUCK4_EN BUCK4_EN: BUCK4 active en mode 1, Activer 0, Désactiver la valeur par défaut est définie par OTP |
| 2 | RW | OTP | BUCK3_EN BUCK3_EN: BUCK3 active en mode 1, Activer 0, Désactiver la valeur par défaut est définie par OTP |
| 1 | RW | OTP | BUCK2_EN BUCK2_EN: BUCK2 active en mode 1, Activer 0, Désactiver la valeur par défaut est définie par OTP |
| 0 | RW | OTP | BUCK1_EN BUCK1_EN: BUCK1 active en mode 1, Activer 0, Désactiver la valeur par défaut est définie par OTP |

### 0x01 — POWER_EN1 {#0x01--power_en1}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK8_EN_MASK BUCK8_EN_MASK : DOIT les écrire en "1" si vous voulez changer le bit correspondant de BUCK8_EN, les bits BUCK8_EN_MASK doivent être clairs lorsque BUCK8_EN bits ont été écrits. |
| 6 | RW | 0x0 | BUCK7_EN_MASK BUCK7_EN_MASK : DOIT les écrire en "1" si vous voulez changer le bit correspondant de BUCK7_EN, les bits BUCK7_EN_MASK doivent être clairs lorsque BUCK7_EN bits ont été écrits. |
| 5 | RW | 0x0 | BUCK6_EN_MASK BUCK6_EN_MASK : DOIT les écrire en "1" si vous voulez changer le bit correspondant de BUCK6_EN, les bits BUCK6_EN_MASK doivent être clairs lorsque BUCK6_EN bits ont été écrits. |
| 4 | RW | 0x0 | BUCK5_EN_MASK BUCK5_EN_MASK : DOIT les écrire en "1" si vous voulez changer le bit correspondant de BUCK5_EN, les bits BUCK5_EN_MASK doivent être clairs lorsque BUCK5_EN bits ont été écrits. |
| 3 | RW | OTP | BUCK8_EN BUCK8_EN: BUCK8 active en mode 1, Activer 0, Désactiver la valeur par défaut est définie par OTP |
| 2 | RW | OTP | BUCK7_EN BUCK7_EN: BUCK7 active en mode 1, Activer 0, Désactiver la valeur par défaut est définie par OTP |
| 1 | RW | OTP | BUCK6_EN BUCK6_EN: BUCK6 active en mode 1, Activer 0, Désactiver la valeur par défaut est définie par OTP |
| 0 | RW | OTP | BUCK5_EN BUCK5_EN: BUCK5 active en mode 1, Activer 0, Désactiver la valeur par défaut est définie par OTP |

### 0x02 — POWER_EN2 {#0x02--power_en2}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | RESV RESV:Réserve |
| 5 | RW | 0x0 | BUCK10_EN_MASK BUCK10_EN_MASK : DOIT les écrire en "1" si vous voulez changer le bit correspondant de BUCK10_EN, les bits BUCK10_EN_MASK doivent être clairs lorsque BUCK10_EN bits ont été écrits. |
| 4 | RW | 0x0 | BUCK9_EN_MASK BUCK9_EN_MASK : DOIT les écrire en "1" si vous voulez changer le bit correspondant de BUCK9_EN, les bits BUCK9_EN_MASK doivent être clairs lorsque BUCK9_EN bits ont été écrits. |
| 3:2 | RW | 0x0 | RESV RESV:Réserve |
| 1 | RW | OTP | BUCK10_EN BUCK10_EN: BUCK10 active en mode 1, Activer 0, Désactiver la valeur par défaut est définie par OTP |
| 0 | RW | OTP | BUCK9_EN BUCK9_EN: BUCK9 active en mode 1, Activer 0, Désactiver la valeur par défaut est définie par OTP |

### 0x03 — POWER_EN3 {#0x03--power_en3}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | NLDO4_EN_MASK NLDO4_EN_MASK : DOIT les écrire en "1" si vous voulez changer le bit correspondant de NLDO4_EN, les bits NLDO4_EN_MASK doivent être clairs lorsque NLDO4_EN bits ont été écrits. |
| 6 | RW | 0x0 | NLDO3_EN_MASK NLDO3_EN_MASK : DOIT les écrire en "1" si vous voulez changer le bit correspondant de NLDO3_EN, les bits NLDO3_EN_MASK doivent être clairs lorsque NLDO3_EN bits ont été écrits. |
| 5 | RW | 0x0 | NLDO2_EN_MASK NLDO2_EN_MASK : DOIT les écrire en "1" si vous voulez changer le bit correspondant de NLDO2_EN, les bits NLDO2_EN_MASK doivent être clairs lorsque NLDO2_EN bits ont été écrits. |
| 4 | RW | 0x0 | NLDO1_EN_MASK NLDO1_EN_MASK : DOIT les écrire en "1" si vous voulez changer le bit correspondant de NLDO1_EN, les bits NLDO1_EN_MASK doivent être clairs lorsque NLDO1_EN bits ont été écrits. |
| 3 | RW | OTP | NLDO4_EN NLDO4_EN: NLDO4 active en mode 1, Activer 0, Désactiver la valeur par défaut est définie par OTP |
| 2 | RW | OTP | NLDO3_EN NLDO3_EN: NLDO3 active en mode 1, Activer 0, Désactiver la valeur par défaut est définie par OTP |
| 1 | RW | OTP | NLDO2_EN NLDO2_EN: NLDO2 active en mode 1, Activer 0, Désactiver la valeur par défaut est définie par OTP |
| 0 | RW | OTP | NLDO1_EN NLDO1_EN: NLDO1 active en mode 1, Activer 0, Désactiver la valeur par défaut est définie par OTP |

### 0x04 — POWER_EN4 {#0x04--power_en4}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | PLDO3_EN_MASK PLDO3_EN_MASK : DOIT les écrire en "1" si vous voulez changer le bit correspondant de PLDO3_EN, les bits PLDO3_EN_MASK doivent être clairs lorsque PLDO3_EN bits ont été écrits. |
| 6 | RW | 0x0 | PLDO2_EN_MASK PLDO2_EN_MASK : DOIT les écrire en "1" si vous voulez changer le bit correspondant de PLDO2_EN, les bits PLDO2_EN_MASK doivent être clairs lorsque PLDO2_EN bits ont été écrits. |
| 5 | RW | 0x0 | PLDO1_EN_MASK PLDO1_EN_MASK : DOIT les écrire en "1" si vous voulez changer le bit correspondant de PLDO1_EN, les bits PLDO1_EN_MASK doivent être clairs lorsque PLDO1_EN bits ont été écrits. |
| 4 | RW | 0x0 | PLDO6_EN_MASK PLDO6_EN_MASK : DOIT les écrire en "1" si vous voulez changer le bit correspondant de PLDO6_EN, les bits PLDO6_EN_MASK doivent être clairs lorsque PLDO6_EN bits ont été écrits. |
| 3 | RW | OTP | PLDO3_EN PLDO3_EN: PLDO3 active en mode 1, Activer 0, Désactiver la valeur par défaut est définie par OTP |
| 2 | RW | OTP | PLDO2_EN PLDO2_EN: PLDO2 active en mode 1, Activer 0, Désactiver la valeur par défaut est définie par OTP |
| 1 | RW | OTP | PLDO1_EN PLDO1_EN: PLDO1 active en mode 1, Activer 0, Désactiver la valeur par défaut est définie par OTP |
| 0 | RW | OTP | PLDO6_EN PLDO6_EN: PLDO6 active en mode 1, Activer 0, Désactiver la valeur par défaut est définie par OTP |

### 0x05 — POWER_EN5 {#0x05--power_en5}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | RESV RESV:Réserve |
| 6 | RW | 0x0 | NLDO5_EN_MASK NLDO5_EN_MASK : DOIT les écrire en "1" si vous voulez changer le bit correspondant de NLDO5_EN, les bits NLDO5_EN_MASK doivent être clairs lorsque NLDO5_EN bits ont été écrits. |
| 5 | RW | 0x0 | PLDO5_EN_MASK PLDO5_EN_MASK : DOIT les écrire en "1" si vous voulez changer le bit correspondant de PLDO5_EN, les bits PLDO5_EN_MASK doivent être clairs lorsque PLDO5_EN bits ont été écrits. |
| 4 | RW | 0x0 | PLDO4_EN_MASK PLDO4_EN_MASK : DOIT les écrire en "1" si vous voulez changer le bit correspondant de PLDO4_EN, les bits PLDO4_EN_MASK doivent être clairs lorsque PLDO4_EN bits ont été écrits. |
| 3 | RW | 0x0 | RESV RESV:Réserve |
| 2 | RW | OTP | NLDO5_EN NLDO5_EN: NLDO5 active en mode 1, Activer 0, Désactiver la valeur par défaut est définie par OTP |
| 1 | RW | OTP | PLDO5_EN PLDO5_EN: PLDO5 active en mode 1, Activer 0, Désactiver la valeur par défaut est définie par OTP |
| 0 | RW | OTP | PLDO4_EN PLDO4_EN: PLDO4 active en mode 1, Activer 0, Désactiver la valeur par défaut est définie par OTP |

### 0x06 — POWER_SLP_EN0 {#0x06--power_slp_en0}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | OTP | BUCK8_SLP_EN BUCK8_SLP_EN: BUCK8 active en mode SLEEP 1, Activer 0, Désactiver la valeur par défaut est définie par otp |
| 6 | RW | OTP | BUCK7_SLP_EN BUCK7_SLP_EN: BUCK7 active en mode SLEEP 1, Activer 0, Désactiver la valeur par défaut est définie par otp |
| 5 | RW | OTP | BUCK6_SLP_EN BUCK6_SLP_EN: BUCK6 active en mode SLEEP 1, Activer 0, Désactiver la valeur par défaut est définie par otp |
| 4 | RW | OTP | BUCK5_SLP_EN BUCK5_SLP_EN: BUCK5 active en mode SLEEP 1, Activer 0, Désactiver la valeur par défaut est définie par otp |
| 3 | RW | OTP | BUCK4_SLP_EN BUCK4_SLP_EN: BUCK4 active en mode SLEEP 1, Activer 0, Désactiver la valeur par défaut est définie par otp |
| 2 | RW | OTP | BUCK3_SLP_EN BUCK3_SLP_EN: BUCK3 active en mode SLEEP 1, Activer 0, Désactiver la valeur par défaut est définie par otp |
| 1 | RW | OTP | BUCK2_SLP_EN BUCK2_SLP_EN: BUCK2 active en mode SLEEP 1, Activer 0, Désactiver la valeur par défaut est définie par otp |
| 0 | RW | OTP | BUCK1_SLP_EN BUCK1_SLP_EN: BUCK1 active en mode SLEEP 1, Activer 0, Désactiver la valeur par défaut est définie par otp |

### 0x07 — POWER_SLP_EN1 {#0x07--power_slp_en1}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | OTP | BUCK10_SLP_EN BUCK10_SLP_EN: BUCK10 active en mode SLEEP 1, Activer 0, Désactiver la valeur par défaut est définie par otp |
| 6 | RW | OTP | BUCK9_SLP_EN BUCK9_SLP_EN: BUCK9 active en mode SLEEP 1, Activer 0, Désactiver la valeur par défaut est définie par otp |
| 5 | RW | OTP | RESV RESV:Réserve |
| 4 | RW | OTP | NLDO5_SLP_EN NLDO5_SLP_EN: NLDO5 active en mode SLEEP 1, Activer 0, Désactiver la valeur par défaut est définie par otp |
| 3 | RW | OTP | NLDO4_SLP_EN NLDO4_SLP_EN: NLDO4 active en mode SLEEP 1, Activer 0, Désactiver la valeur par défaut est définie par otp |
| 2 | RW | OTP | NLDO3_SLP_EN NLDO3_SLP_EN: NLDO3 active en mode SLEEP 1, Activer 0, Désactiver la valeur par défaut est définie par otp |
| 1 | RW | OTP | NLDO2_SLP_EN NLDO2_SLP_EN: NLDO2 active en mode SLEEP 1, Activer 0, Désactiver la valeur par défaut est définie par otp |
| 0 | RW | OTP | NLDO1_SLP_EN NLDO1_SLP_EN: NLDO1 active en mode SLEEP 1, Activer 0, Désactiver la valeur par défaut est définie par otp |

### 0x08 — POWER_SLP_EN2 {#0x08--power_slp_en2}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | RESV RESV:Réserve |
| 5 | RW | OTP | PLDO5_SLP_EN PLDO5_SLP_EN: PLDO5 active en mode SLEEP 1, Activer 0, Désactiver la valeur par défaut est définie par otp |
| 4 | RW | OTP | PLDO4_SLP_EN PLDO4_SLP_EN: PLDO4 active en mode SLEEP 1, Activer 0, Désactiver la valeur par défaut est définie par otp |
| 3 | RW | OTP | PLDO3_SLP_EN PLDO3_SLP_EN: PLDO3 active en mode SLEEP 1, Activer 0, Désactiver la valeur par défaut est définie par otp |
| 2 | RW | OTP | PLDO2_SLP_EN PLDO2_SLP_EN: PLDO2 active en mode SLEEP 1, Activer 0, Désactiver la valeur par défaut est définie par otp |
| 1 | RW | OTP | PLDO1_SLP_EN PLDO1_SLP_EN: PLDO1 active en mode SLEEP 1, Activer 0, Désactiver la valeur par défaut est définie par otp |
| 0 | RW | OTP | PLDO6_SLP_EN PLDO6_SLP_EN: PLDO6 active en mode SLEEP 1, Activer 0, Désactiver la valeur par défaut est définie par otp |

### 0x09 — POWER_DISCHRG_EN0 {#0x09--power_dischrg_en0}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x1 | BUCK8_DISCHG_EN BUCK8_DISCHG_EN: La décharge BUCK8 active lorsque le canal est hors tension 0: Désactiver 1:enable |
| 6 | RW | 0x1 | BUCK7_DISCHG_EN BUCK7_DISCHG_EN: La décharge BUCK7 active lorsque le canal est hors tension 0: Désactiver 1:enable |
| 5 | RW | 0x1 | BUCK6_DISCHG_EN BUCK6_DISCHG_EN: La décharge BUCK6 active lorsque le canal est hors tension 0: Désactiver 1:enable |
| 4 | RW | 0x1 | BUCK5_DISCHG_EN BUCK5_DISCHG_EN: La décharge BUCK5 active lorsque le canal est hors tension 0: Désactiver 1:enable |
| 3 | RW | 0x1 | BUCK4_DISCHG_EN BUCK4_DISCHG_EN: La décharge BUCK4 active lorsque le canal est hors tension 0: Désactiver 1:enable |
| 2 | RW | 0x1 | BUCK3_DISCHG_EN BUCK3_DISCHG_EN: La décharge BUCK3 active lorsque le canal est hors tension 0: Désactiver 1:enable |
| 1 | RW | 0x1 | BUCK2_DISCHG_EN BUCK2_DISCHG_EN: La décharge BUCK2 active lorsque le canal est hors tension 0: Désactiver 1:enable |
| 0 | RW | 0x1 | BUCK1_DISCHG_EN BUCK1_DISCHG_EN: La décharge BUCK1 active lorsque le canal est hors tension 0: Désactiver 1:enable |

### 0x0A — POWER_DISCHRG_EN1 {#0x0a--power_dischrg_en1}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x1 | BUCK10_DISCHG_EN BUCK10_DISCHG_EN: La décharge BUCK10 active lorsque le canal est hors tension 0: Désactiver 1:enable |
| 6 | RW | 0x1 | BUCK9_DISCHG_EN BUCK9_DISCHG_EN: La décharge BUCK9 active lorsque le canal est hors tension 0: Désactiver 1:enable |
| 5 | RW | 0x0 | RESV RESV:Réserve |
| 4 | RW | 0x1 | NLDO5_DISCHG_EN NLDO5_DISCHG_EN: La décharge NLDO5 active lorsque le canal est hors tension 0: Désactiver 1:enable |
| 3 | RW | 0x1 | NLDO4_DISCHG_EN NLDO4_DISCHG_EN: La décharge NLDO4 active lorsque le canal est hors tension 0: Désactiver 1:enable |
| 2 | RW | 0x1 | NLDO3_DISCHG_EN NLDO3_DISCHG_EN: La décharge NLDO3 active lorsque le canal est hors tension 0: Désactiver 1:enable |
| 1 | RW | 0x1 | NLDO2_DISCHG_EN NLDO2_DISCHG_EN: La décharge NLDO2 active lorsque le canal est hors tension 0: Désactiver 1:enable |
| 0 | RW | 0x1 | NLDO1_DISCHG_EN NLDO1_DISCHG_EN: La décharge NLDO1 active lorsque le canal est hors tension 0: Désactiver 1:enable |

### 0x0B — POWER_DISCHRG_EN2 {#0x0b--power_dischrg_en2}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | RESV RESV:Réserve |
| 5 | RW | 0x1 | PLDO6_DISCHG_EN PLDO6_DISCHG_EN: La décharge PLDO6 active lorsque le canal est hors tension 0: Désactiver 1:enable |
| 4 | RW | 0x1 | PLDO5_DISCHG_EN PLDO5_DISCHG_EN: La décharge PLDO5 active lorsque le canal est hors tension 0: Désactiver 1:enable |
| 3 | RW | 0x1 | PLDO4_DISCHG_EN PLDO4_DISCHG_EN: La décharge PLDO4 active lorsque le canal est hors tension 0: Désactiver 1:enable |
| 2 | RW | 0x1 | PLDO3_DISCHG_EN PLDO3_DISCHG_EN: La décharge PLDO3 active lorsque le canal est hors tension 0: Désactiver 1:enable |
| 1 | RW | 0x1 | PLDO2_DISCHG_EN PLDO2_DISCHG_EN: La décharge PLDO2 active lorsque le canal est hors tension 0: Désactiver 1:enable |
| 0 | RW | 0x1 | PLDO1_DISCHG_EN PLDO1_DISCHG_EN: La décharge PLDO1 active lorsque le canal est hors tension 0: Désactiver 1:enable |

### 0x0C — BUCK_FB_CONFIG {#0x0c--buck_fb_config}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK10_LP_EN BUCK10_LP_EN: La fonction de faible puissance permet le bit de BUCK10 0: désactiver 1:enable |
| 6 | RW | 0x0 | BUCK9_LP_EN BUCK9_LP_EN: La fonction de faible puissance permet le bit de BUCK9 0: désactiver 1:enable |
| 5 | RW | 0x0 | RESV RESV:Réserve |
| 4 | RW | 0x0 | PLDO_SLP_LP_EN PLDO_SLP_LP_EN: Fonction de faible puissance active bit de PLDO 0: désactivé 1:enable |
| 3 | RW | 0x0 | NLDO_SLP_LP_EN NLDO_SLP_LP_EN: Fonction de faible puissance active bit de NLDO 0: désactivé 1:enable |
| 2 | RW | 0x0 | BK_LDO3V_LPEN BUCK3_LP_EN: Fonction basse puissance active bit de 3VLDO 0: désactiver 1:enable |
| 1 | RW | 0x0 | BK_LDO3V_BPEN BK_LDO3V_BPEN: 3V LDO désactivé et court à VDD activer bit 0: désactiver 1:enable |
| 0 | RW | 0X1 | BK_LDO3V_EN BK_LDO3V_EN: activez le bit de BK_LDO3V 0: désactivez 1:enable |

### 0x0D — SLP_LP_CONFIG {#0x0d--slp_lp_config}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK8_LP_EN BUCK8_LP_EN: La fonction de faible puissance permet le bit de BUCK8 0: désactiver 1:enable |
| 6 | RW | 0x0 | BUCK7_LP_EN BUCK7_LP_EN: La fonction de faible puissance permet le bit de BUCK7 0: désactiver 1:enable |
| 5 | RW | 0x0 | BUCK6_LP_EN BUCK6_LP_EN: La fonction de faible puissance permet le bit de BUCK6 0: désactiver 1:enable |
| 4 | RW | 0x0 | BUCK5_LP_EN BUCK5_LP_EN: La fonction de faible puissance permet le bit de BUCK5 0: désactiver 1:enable |
| 3 | RW | 0x0 | BUCK4_LP_EN BUCK4_LP_EN: La fonction de faible puissance permet le bit de BUCK4 0: désactiver 1:enable |
| 2 | RW | 0x0 | BUCK3_LP_EN BUCK3_LP_EN: La fonction de faible puissance permet le bit de BUCK3 0: désactiver 1:enable |
| 1 | RW | 0x0 | BUCK2_LP_EN BUCK2_LP_EN: La fonction de faible puissance permet le bit de BUCK2 0: désactiver 1:enable |
| 0 | RW | 0X1 | BUCK1_LP_EN BUCK1_LP_EN: La fonction de faible puissance permet le bit de BUCK1 0: désactiver 1:enable |

### 0x0E — POWER_FPWM_EN0 {#0x0e--power_fpwm_en0}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK8_ON_FPWM BUCK8_ON_FPWM: BUCK8 Sélection de mode PWM forcé 1, mode PWM forcé en mode actif; 0, mode de changement automatique PWM/PFM |
| 6 | RW | 0x0 | BUCK7_ON_FPWM BUCK7_ON_FPWM: BUCK7 Sélection de mode PWM forcé 1, mode PWM forcé en mode actif; 0, mode de changement automatique PWM/PFM |
| 5 | RW | 0x0 | BUCK6_ON_FPWM BUCK6_ON_FPWM: BUCK6 Sélection de mode PWM forcé 1, mode PWM forcé en mode actif; 0, mode de changement automatique PWM/PFM |
| 4 | RW | 0x0 | BUCK5_ON_FPWM BUCK5_ON_FPWM: BUCK5 Sélection de mode PWM forcé 1, mode PWM forcé en mode actif; 0, mode de changement automatique PWM/PFM |
| 3 | RW | 0x0 | BUCK4_ON_FPWM BUCK4_ON_FPWM: BUCK4 Sélection de mode PWM forcé 1, mode PWM forcé en mode actif; 0, mode de changement automatique PWM/PFM |
| 2 | RW | 0x0 | BUCK3_ON_FPWM BUCK3_ON_FPWM: BUCK3 Sélection de mode PWM forcé 1, mode PWM forcé en mode actif; 0, mode de changement automatique PWM/PFM |
| 1 | RW | 0x0 | BUCK2_ON_FPWM BUCK2_ON_FPWM: BUCK2 Sélection de mode PWM forcé 1, mode PWM forcé en mode actif; 0, mode de changement automatique PWM/PFM |
| 0 | RW | 0X1 | BUCK1_ON_FPWM BUCK1_ON_FPWM: BUCK1 Sélection de mode PWM forcé 1, mode PWM forcé en mode actif; 0, mode de changement automatique PWM/PFM |

### 0x0F — POWER_FPWM_EN1 {#0x0f--power_fpwm_en1}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:2 | RW | 0x0 | RESV RESV:Réserve |
| 1 | RW | 0x0 | BUCK10_ON_FPWM BUCK10_ON_FPWM: BUCK10 Sélection de mode PWM forcé 1, mode PWM forcé en mode actif; 0, mode de changement automatique PWM/PFM |
| 0 | RW | 0X1 | BUCK9_ON_FPWM BUCK9_ON_FPWM: BUCK9 Sélection de mode PWM forcé 1, mode PWM forcé en mode actif; 0, mode de changement automatique PWM/PFM |

### 0x10 — BUCK1_CONFIG {#0x10--buck1_config}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x1 | BUCK1_RATE BUCK1_RATE: Taux de variation de tension après DVS(2M clack), 3BIT, BIT&lt;2&gt; au registre EB 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 5:3 | RW | 0x4 | BUCK1_ILPK BUCK1_ILPK: BUCK1 pic-current limite selection, DOIT être réglé avec le BUCK1_ ILLVL (écrire le même code) 000:6.4A 001:7.0A 010:7.6A 011:8.3A 100:9A 101:98A 110:10,7A 111:11.6A |
| 2:0 | RW | 0x4 | BUCK1_ILVL BUCK1_ILVL: BUCK1 vallon current limite select, réglage de liaison avec le BUCK1_ ILPK (écrire le même code) 000:5.0A 001:5,4A 010:5,9A 011:6,4A 100:7A 101:7,6A 110:8,3A 111:9,0A |

### 0x11 — BUCK2_CONFIG {#0x11--buck2_config}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x1 | BUCK2_RATE BUCK2_RATE: Taux de variation de tension après DVS(2M clack), 3BIT, BIT&lt;2&gt; au registre EB 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 5:3 | RW | 0x4 | BUCK2_ILPK BUCK2_ILPK: BUCK1 pic limite de courant sélectionner, DOIT régler la liaison avec le BUCK2_ILVL (écrire le même code) 000:4.8A 001:5.3A 010:5.8A 011:6.4A 100:7A 101:7.7A 110:8.5A 111:9.3A |
| 2:0 | RW | 0x4 | BUCK2_ILVL BUCK2_ILVL: BUCK2 vallon current limite select, réglage de liaison avec le BUCK2_ILPK (écrire le même code) 000:3.4A 001:3.8A 010:4.1A 011:4.5A 100:5A 101:5.5A 110:6.1A 111:6.7A |

### 0x12 — BUCK3_CONFIG {#0x12--buck3_config}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x1 | BUCK3_RATE BUCK3_RATE: Taux de variation de tension après DVS(2M clack), 3BIT, BIT&lt;2&gt; au registre EB 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 5:3 | RW | 0x4 | BUCK3_ILPK BUCK3_ILPK: BUCK3 pic limite de courant sélectionner, DOIT régler la liaison avec le BUCK3_ILVL (écrire le même code) 000:4.8A 001:5.3A 010:5.8A 011:6.4A 100:7A 101:7.7A 110:8.5A 111:9.3A |
| 2:0 | RW | 0x4 | BUCK3_ILVL BUCK3_ILVL: BUCK3 vallon current limite selection, réglage de liaison avec le BUCK3_ILPK (écrire le même code) 000:3.4A 001:3.8A 010:4.1A 011:4.6A 100:5A 101:5.5A 110:6.1A 111:6.7A |

### 0x13 — BUCK4_CONFIG {#0x13--buck4_config}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x1 | BUCK4_RATE BUCK4_RATE: Taux de variation de tension après DVS(2M clack), 3BIT, BIT&lt;2&gt; au registre EB 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 5:3 | RW | 0x4 | BUCK4_ILPK BUCK4_ILPK: BUCK4 pic limite de courant sélectionner, DOIT régler la liaison avec le BUCK4_ILVL (écrire le même code) 000:4.8A 001:5.3A 010:5.8A 011:6.4A 100:7A 101:7.7A 110:8.5A 111:9.3A |
| 2:0 | RW | 0x4 | BUCK4_ILVL BUCK4_ILVL: BUCK4 vallon current limite select, réglage de liaison avec le BUCK4_ILPK (écrire le même code) 000:3.4A 001:3.8A 010:4.1A 011:4.5A 100:5A 101:5.5A 110:6.1A 111:6.7A |

### 0x14 — BUCK5_CONFIG {#0x14--buck5_config}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x1 | BUCK5_RATE BUCK5_RATE: Taux de variation de tension après DVS(2M clack), 3BIT, BIT&lt;2&gt; au registre EB 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 5:3 | RW | 0x4 | BUCK5_ILPK BUCK5_ILPK: BUCK5 pic limite de courant sélectionner, DOIT régler la liaison avec le BUCK5_ILVL (écrire le même code) 000:2.7A 001:3A 010:3.3A 011:3.6A 100:4A 101:4.4A 110:4.8A 111:5.3A |
| 2:0 | RW | 0x4 | BUCK5_ILVL BUCK5_ILVL: BUCK5 vallon current limite select, réglage de liaison avec le BUCK5_ILPK (écrire le même code) 000:2.2A 001:2.4A 010:2.6A 011:2.9A 100:3.2A 101:3.5A 110:3.9A 111:4.3A |

### 0x15 — BUCK6_CONFIG {#0x15--buck6_config}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x1 | BUCK6_RATE BUCK6_RATE: Taux de variation de tension après DVS(2M clack), 3BIT, BIT&lt;2&gt; au registre EB 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 5:3 | RW | 0x4 | BUCK6_ILPK BUCK6_ILPK: BUCK6 pic limite de courant sélectionner, DOIT régler la liaison avec le BUCK6_ILVL (écrire le même code) 000:2.7A 001:3A 010:3.3A 011:3.6A 100:4A 101:4.4A 110:4.8A 111:5.3A |
| 2:0 | RW | 0x4 | BUCK6_ILVL BUCK6_ILVL: BUCK6 vallon current limite select, réglage de liaison avec le BUCK6_ILPK (écrire le même code) 000:2.2A 001:2.4A 010:2.6A 011:2.9A 100:3.2A 101:3.5A 110:3.9A 111:4.3A |

### 0x16 — BUCK7_CONFIG {#0x16--buck7_config}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x1 | BUCK7_RATE BUCK7_RATE: Taux de variation de tension après DVS(2M clack), 3BIT, BIT&lt;2&gt; au registre EB 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 5:3 | RW | 0x4 | BUCK7_ILPK BUCK7_ILPK: BUCK7 pic limite de courant sélectionner, DOIT régler la liaison avec le BUCK1_ILVL (écrire le même code) 000:2.7A 001:3A 010:3.3A 011:3.6A 100:4A 101:4.4A 110:4.8A 111:5.3A |
| 2:0 | RW | 0x4 | BUCK7_ILVL BUCK7_ILVL: BUCK7 vallon current limite select, réglage de liaison avec le BUCK7_ILPK (écrire le même code) 000:2.2A 001:2.4A 010:2.6A 011:2.9A 100:3.2A 101:3.5A 110:3.9A 111:4.3A |

### 0x17 — BUCK8_CONFIG {#0x17--buck8_config}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x1 | BUCK8_RATE BUCK8_RATE: Taux de variation de tension après DVS(2M clack), 3BIT, BIT&lt;2&gt; au registre EB 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 5:3 | RW | 0x4 | BUCK8_ILPK BUCK8_ILPK: BUCK8 pic limite de courant sélectionner, DOIT régler la liaison avec le BUCK8_ILVL (écrire le même code) 000:2.7A 001:3A 010:3.3A 011:3.6A 100:4A 101:4.4A 110:4.8A 111:5.3A |
| 2:0 | RW | 0x4 | BUCK8_ILVL BUCK8_ILVL: BUCK8 vallon current limite select, réglage de liaison avec le BUCK8_ILPK (écrire le même code) 000:2.2A 001:2.4A 010:2.6A 011:2.9A 100:3.2A 101:3.5A 110:3.9A 111:4.3A |

### 0x18 — BUCK9_CONFIG {#0x18--buck9_config}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x1 | BUCK9_RATE BUCK9_RATE: Taux de variation de tension après DVS(2M clack), 3BIT, BIT&lt;2&gt; au registre EA 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 5:3 | RW | 0x4 | BUCK9_ILPK BUCK9_ILPK: BUCK9 pic-current limite selection, DOIT être réglé avec le BUCK9_ILVL (écrire le même code) 000:2.7A 010:3A 010:3.3A 011:3.6A 100:4A 101:4.4A 110:4.8A 111:5.3A |
| 2:0 | RW | 0x4 | BUCK9_ILVL BUCK9_ILVL: BUCK9 vallon current limite select, réglage de liaison avec le BUCK9_ILPK (écrire le même code) 000:2.2A 001:2.4A 010:2.6A 011:2.9A 100:3.2A 101:3.5A 110:3.9A 111:4.3A |

### 0x19 — BUCK10_CONFIG {#0x19--buck10_config}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x1 | BUCK10_RATE BUCK10_RATE: Taux de variation de tension après DVS(2M clack), 3BIT, BIT&lt;2&gt; au registre EA 000: 4lsb/1clk;001: 2lsb/4clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 5:3 | RW | 0x4 | BUCK10_ILPK BUCK10_ILPK: BUCK10 pic limite de courant sélectionner, DOIT régler la liaison avec le BUCK10_ILVL (écrire le même code) 000:2.7A 001:3A 010:3.3A 011:3.6A 100:4A 101:4.4A 110:4.8A 111:5.3A |
| 2:0 | RW | 0x4 | BUCK10_ILVL BUCK10_ILVL: BUCK10 vallon current limite select, réglage de liaison avec le BUCK10_ILPK (écrire le même code) 000:2.2A 001:2.4A 010:2.6A 011:2.9A 100:3.2A 101:3.5A 110:3.9A 111:4.3A |

### 0x1A — BUCK1_ON_VSEL {#0x1a--buck1_on_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK1_ON_VSEL BUCK1_ON_VSEL: BUCK1 sélection de tension en mode actif, 0.5V~1.5V(step=6.25mV), 1.5~3.4V(step=25mV) le décodement des bits de détail indiqué dans la feuille appelée "Décoder" la valeur par défaut est définie par OTP. |

### 0x1B — BUCK2_ON_VSEL {#0x1b--buck2_on_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK2_ON_VSEL BUCK2_ON_VSEL: BUCK2 sélection de tension en mode actif, 0.5V~1.5V(step=6.25mV), 1.5~3.4V(step=25mV) le décodement des bits de détail indiqué dans la feuille appelée "Décoder" la valeur par défaut est définie par OTP. |

### 0x1C — BUCK3_ON_VSEL {#0x1c--buck3_on_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK3_ON_VSEL BUCK3_ON_VSEL: BUCK3 sélection de tension en mode actif, 0.5V~1.5V(step=6.25mV), 1.5~3.4V(step=25mV) le décodement des bits de détail indiqué dans la feuille appelée "Décoder" la valeur par défaut est définie par OTP. |

### 0x1D — BUCK4_ON_VSEL {#0x1d--buck4_on_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK4_ON_VSEL BUCK4_ON_VSEL: BUCK4 sélection de tension en mode actif, 0.5V~1.5V(step=6.25mV), 1.5~3.4V(step=25mV) le décodement des bits de détail indiqué dans la feuille appelée "Décoder" la valeur par défaut est définie par OTP. |

### 0x1E — BUCK5_ON_VSEL {#0x1e--buck5_on_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK5_ON_VSEL BUCK5_ON_VSEL: BUCK5 sélection de tension en mode actif, 0.5V~1.5V(step=6.25mV), 1.5~3.4V(step=25mV) le décodement des bits de détail indiqué dans la feuille appelée "Décoder" la valeur par défaut est définie par OTP. |

### 0x1F — BUCK6_ON_VSEL {#0x1f--buck6_on_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK6_ON_VSEL BUCK6_ON_VSEL: BUCK1 sélection de tension en mode actif, 0.5V~1.5V(step=6.25mV), 1.5~3.4V(step=25mV) le décodement des bits de détail indiqué dans la feuille appelée "Décoder" la valeur par défaut est définie par OTP. |

### 0x20 — BUCK7_ON_VSEL {#0x20--buck7_on_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK7_ON_VSEL BUCK7_ON_VSEL: BUCK7 sélection de tension en mode actif, 0.5V~1.5V(step=6.25mV), 1.5~3.4V(step=25mV) le décodement des bits de détail indiqué dans la feuille appelée "Décoder" la valeur par défaut est définie par OTP. |

### 0x21 — BUCK8_ON_VSEL {#0x21--buck8_on_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK8_ON_VSEL BUCK8_ON_VSEL: BUCK8 sélection de tension en mode actif, 0.5V~1.5V(step=6.25mV), 1.5~3.4V(step=25mV) le décodement des bits de détail indiqué dans la feuille appelée "Décoder" la valeur par défaut est définie par OTP. |

### 0x22 — BUCK9_ON_VSEL {#0x22--buck9_on_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK9_ON_VSEL BUCK9_ON_VSEL: BUCK9 sélection de tension en mode actif, 0.5V~1.5V(step=6.25mV), 1.5~3.4V(step=25mV) le décodement des bits de détail indiqué dans la feuille appelée "Décoder" la valeur par défaut est définie par OTP. |

### 0x23 — BUCK10_ON_VSEL {#0x23--buck10_on_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK10_ON_VSEL BUCK10_ON_VSEL: BUCK10 sélection de tension en mode actif, 0.5V~1.5V(step=6.25mV), 1.5~3.4V(step=25mV) le décodement des bits de détail indiqué dans la feuille appelée "Décoder" la valeur par défaut est définie par OTP. |

### 0x24 — BUCK1_SLP_VSEL {#0x24--buck1_slp_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK1_SLP_VSEL BUCK1_SLP_VSEL: BUCK1 SLEEP mode tension selection, 0.5V~1.5V(step=6.25mV), 1.5~3.4V(step=25mV) le décode de détails bits montré dans la feuille appelée "Décoder" la valeur par défaut est définie par OTP. |

### 0x25 — BUCK2_SLP_VSEL {#0x25--buck2_slp_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK2_SLP_VSEL BUCK2_SLP_VSEL: BUCK2 SLEEP mode tension selection, 0.5V~1.5V(step=6.25mV), 1.5~3.4V(step=25mV) le décode de détails bits montré dans la feuille appelée "Décoder" la valeur par défaut est définie par OTP. |

### 0x26 — BUCK3_SLP_VSEL {#0x26--buck3_slp_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK3_SLP_VSEL BUCK3_SLP_VSEL: BUCK3 SLEEP mode tension selection, 0.5V~1.5V(step=6.25mV), 1.5~3.4V(step=25mV) le décode de détails bits montré dans la feuille appelée "Décoder" la valeur par défaut est définie par OTP. |

### 0x27 — BUCK4_SLP_VSEL {#0x27--buck4_slp_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK4_SLP_VSEL BUCK4_SLP_VSEL: BUCK4 SLEEP mode tension selection, 0.5V~1.5V(step=6.25mV), 1.5~3.4V(step=25mV) le décode de détails bits montré dans la feuille appelée "Décoder" la valeur par défaut est définie par OTP. |

### 0x28 — BUCK5_SLP_VSEL {#0x28--buck5_slp_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK5_SLP_VSEL BUCK5_SLP_VSEL: BUCK5 SLEEP mode tension selection, 0.5V~1.5V(step=6.25mV), 1.5~3.4V(step=25mV) le décode de détails bits montré dans la feuille appelée "Décoder" la valeur par défaut est définie par OTP. |

### 0x29 — BUCK6_SLP_VSEL {#0x29--buck6_slp_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK6_SLP_VSEL BUCK6_SLP_VSEL: BUCK6 SLEEP mode tension selection, 0.5V~1.5V(step=6.25mV), 1.5~3.4V(step=25mV) le décode de détails bits montré dans la feuille appelée "Décoder" la valeur par défaut est définie par OTP. |

### 0x2A — BUCK7_SLP_VSEL {#0x2a--buck7_slp_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK7_SLP_VSEL BUCK7_SLP_VSEL: BUCK7 SLEEP mode tension selection, 0.5V~1.5V(step=6.25mV), 1.5~3.4V(step=25mV) le décode de détails bits montré dans la feuille appelée "Décoder" la valeur par défaut est définie par OTP. |

### 0x2B — BUCK8_SLP_VSEL {#0x2b--buck8_slp_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK8_SLP_VSEL BUCK8_SLP_VSEL: BUCK8 SLEEP mode tension selection, 0.5V~1.5V(step=6.25mV), 1.5~3.4V(step=25mV) le décode de détails bits montré dans la feuille appelée "Décoder" la valeur par défaut est définie par OTP. |

### 0x2C — BUCK9_SLP_VSEL {#0x2c--buck9_slp_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK9_SLP_VSEL BUCK9_SLP_VSEL: BUCK9 SLEEP mode tension selection, 0.5V~1.5V(step=6.25mV), 1.5~3.4V(step=25mV) le décode de détails bits montré dans la feuille appelée "Décoder" la valeur par défaut est définie par OTP. |

### 0x2D — BUCK10_SLP_VSEL {#0x2d--buck10_slp_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | BUCK10_SLP_VSEL BUCK10_SLP_VSEL: BUCK10 SLEEP mode tension selection, 0.5V~1.5V(step=6.25mV), 1.5~3.4V(step=25mV) le décode de détails bits montré dans la feuille appelée "Décoder" la valeur par défaut est définie par OTP. |

### 0x3C — BUCK_DEBUG13 {#0x3c--buck_debug13}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK2_CMIN_ENB BUCK2_CMIN_ENB: la limite de courant min BUCK2 permet. 0:Activer 1: Désactiver |
| 6:4 | RW | 0x4 | BUCK2_CMIN_SEL BUCK2_CMIN_SEL: BUCK2 min limite de courant sélectionner. En milliers:1.1A; 001:1A; 010:0,906A; 011:0,805A; 100:0,716A; 101:0,636A; 110:0,566A; 111:0,503A |
| 3 | RW | 0x0 | BUCK1_CMIN_ENB BUCK1_CMIN_ENB: la limite de courant min BUCK1 permet. 0:Activer 1: Désactiver |
| 2:0 | RW | 0x4 | BUCK1_CMIN_SEL BUCK1_CMIN_SEL: BUCK1 min limite de courant sélectionner. En milliers:1.1A; 001:1A; 010:0,906A; 011:0,805A; 100:0,716A; 101:0,636A; 110:0,566A; 111:0,503A |

### 0x3D — BUCK_DEBUG14 {#0x3d--buck_debug14}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK4_CMIN_ENB BUCK4_CMIN_ENB: la limite de courant min BUCK4 permet. 0:Activer 1: Désactiver |
| 6:4 | RW | 0x4 | BUCK4_CMIN_SEL BUCK4_CMIN_SEL: BUCK4 min limite de courant sélectionner. En milliers:1.1A; 001:1A; 010:0,906A; 011:0,805A; 100:0,716A; 101:0,636A; 110:0,566A; 111:0,503A |
| 3 | RW | 0x0 | BUCK3_CMIN_ENB BUCK3_CMIN_ENB: la limite de courant min BUCK3 permet. 0:Activer 1: Désactiver |
| 2:0 | RW | 0x4 | BUCK3_CMIN_SEL BUCK3_CMIN_SEL: BUCK3 min limite de courant sélectionner. En milliers:1.1A; 001:1A; 010:0,906A; 011:0,805A; 100:0,716A; 101:0,636A; 110:0,566A; 111:0,503A |

### 0x3E — BUCK_DEBUG15 {#0x3e--buck_debug15}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK6_CMIN_ENB BUCK6_CMIN_ENB: la limite de courant min BUCK6 permet. 0:Activer 1: Désactiver |
| 6:4 | RW | 0x4 | BUCK6_CMIN_SEL BUCK6_CMIN_SEL: BUCK6 min limite de courant sélectionner. Les États membres ont adopté des mesures visant à promouvoir la coopération entre les organisations non gouvernementales et les organisations non gouvernementales. |
| 3 | RW | 0x0 | BUCK5_CMIN_ENB BUCK5_CMIN_ENB: la limite de courant min BUCK5 permet. 0:Activer 1: Désactiver |
| 2:0 | RW | 0x4 | BUCK5_CMIN_SEL BUCK5_CMIN_SEL: BUCK5 min limite de courant sélectionner. Les États membres ont adopté des mesures visant à promouvoir la coopération entre les organisations non gouvernementales et les organisations non gouvernementales. |

### 0x3F — BUCK_DEBUG16 {#0x3f--buck_debug16}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK8_CMIN_ENB BUCK8_CMIN_ENB: la limite de courant min BUCK8 permet. 0:Activer 1: Désactiver |
| 6:4 | RW | 0x4 | BUCK8_CMIN_SEL BUCK8_CMIN_SEL: BUCK8 min limite de courant sélectionner. Les États membres ont adopté des mesures visant à promouvoir la coopération entre les organisations non gouvernementales et les organisations non gouvernementales. |
| 3 | RW | 0x0 | BUCK7_CMIN_ENB BUCK7_CMIN_ENB: la limite de courant min BUCK7 permet. 0:Activer 1: Désactiver |
| 2:0 | RW | 0x4 | BUCK7_CMIN_SEL BUCK7_CMIN_SEL: BUCK7 min limite de courant sélectionner. Les États membres ont adopté des mesures visant à promouvoir la coopération entre les organisations non gouvernementales et les organisations non gouvernementales. |

### 0x40 — BUCK_DEBUG17 {#0x40--buck_debug17}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK10_CMIN_ENB BUCK10_CMIN_ENB: la limite de courant min BUCK10 permet. 0:Activer 1: Désactiver |
| 6:4 | RW | 0x4 | BUCK10_CMIN_SEL BUCK10_CMIN_SEL: BUCK10 min limite de courant sélectionner. Les États membres ont adopté des mesures visant à promouvoir la coopération entre les organisations non gouvernementales et les organisations non gouvernementales. |
| 3 | RW | 0x0 | BUCK9_CMIN_ENB BUCK9_CMIN_ENB: la limite de courant min BUCK9 permet. 0:Activer 1: Désactiver |
| 2:0 | RW | 0x4 | BUCK9_CMIN_SEL BUCK9_CMIN_SEL: BUCK9 min limite de courant sélectionner. Les États membres ont adopté des mesures visant à promouvoir la coopération entre les organisations non gouvernementales et les organisations non gouvernementales. |

### 0x42 — NLDO_IMAX {#0x42--nldo_imax}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | RESV RESV:Réserve |
| 6 | RW | 0x0 | RESV RESV:Réserve |
| 5 | RW | 0x0 | RESV RESV:Réserve |
| 4 | RW | 0x0 | NLDO5_IMAX NLDO5_IMAX: NLDO5 réglage de la limite de courant 0: normale, 1: 130% de la valeur normale |
| 3 | RW | 0x0 | NLDO4_IMAX NLDO4_IMAX: NLDO4 réglage de la limite de courant 0: normale, 1: 130% de la valeur normale |
| 2 | RW | 0x0 | NLDO3_IMAX NLDO3_IMAX: NLDO3 réglage de la limite de courant 0: normale, 1: 130% de la valeur normale |
| 1 | RW | 0x0 | NLDO2_IMAX NLDO2_IMAX: NLDO2 réglage de la limite de courant 0: normale, 1: 130% de la valeur normale |
| 0 | RW | 0x0 | NLDO1_IMAX NLDO1_IMAX: NLDO1 réglage de la limite de courant 0: normale, 1: 130% de la valeur normale |

### 0x43 — NLDO1_ON_VSEL {#0x43--nldo1_on_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | NLDO1_ON_VSEL NLDO1_ON_VSEL: sélection de tension en mode actif NLDO1, 0.5V~3.4V(step=12.5mV). Le décode des bits de détail affiché dans la feuille appelée "Décoder".La valeur par défaut est définie par OTP. |

### 0x44 — NLDO2_ON_VSEL {#0x44--nldo2_on_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | NLDO2_ON_VSEL NLDO2_ON_VSEL: sélection de tension en mode actif NLDO2, 0.5V~3.4V(step=12.5mV). Le décode des bits de détail affiché dans la feuille appelée "Décoder".La valeur par défaut est définie par OTP. |

### 0x45 — NLDO3_ON_VSEL {#0x45--nldo3_on_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | NLDO3_ON_VSEL NLDO3_ON_VSEL: sélection de tension en mode actif NLDO3, 0.5V~3.4V(step=12.5mV). Le décode des bits de détail affiché dans la feuille appelée "Décoder".La valeur par défaut est définie par OTP. |

### 0x46 — NLDO4_ON_VSEL {#0x46--nldo4_on_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | NLDO4_ON_VSEL NLDO4_ON_VSEL: sélection de tension en mode actif NLDO4, 0.5V~3.4V(step=12.5mV). Le décode des bits de détail affiché dans la feuille appelée "Décoder".La valeur par défaut est définie par OTP. |

### 0x47 — NLDO5_ON_VSEL {#0x47--nldo5_on_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | NLDO5_ON_VSEL NLDO5_ON_VSEL: sélection de tension en mode actif NLDO5, 0.5V~3.4V(step=12.5mV). Le décode des bits de détail affiché dans la feuille appelée "Décoder".La valeur par défaut est définie par OTP. |

### 0x48 — NLDO1_SLP_VSEL {#0x48--nldo1_slp_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | NLDO1_SLP_VSEL NLDO1_SLP_VSEL: NLDO1 sélection de tension du mode SLEEP, 0.5V~3.4V(step=12.5mV). Le décode des bits de détail affiché dans la feuille appelée "Décoder".La valeur par défaut est définie par OTP. |

### 0x49 — NLDO2_SLP_VSEL {#0x49--nldo2_slp_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | NLDO2_SLP_VSEL NLDO2_SLP_VSEL: NLDO2 sélection de tension du mode SLEEP, 0.5V~3.4V(step=12.5mV). Le décode des bits de détail affiché dans la feuille appelée "Décoder".La valeur par défaut est définie par OTP. |

### 0x4A — NLDO3_SLP_VSEL {#0x4a--nldo3_slp_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | NLDO3_SLP_VSEL NLDO3_SLP_VSEL: NLDO3 sélection de tension du mode SLEEP, 0.5V~3.4V(step=12.5mV). Le décode des bits de détail affiché dans la feuille appelée "Décoder".La valeur par défaut est définie par OTP. |

### 0x4B — NLDO4_SLP_VSEL {#0x4b--nldo4_slp_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | NLDO4_SLP_VSEL NLDO4_SLP_VSEL: NLDO4 sélection de tension du mode SLEEP, 0.5V~3.4V(step=12.5mV). Le décode des bits de détail affiché dans la feuille appelée "Décoder".La valeur par défaut est définie par OTP. |

### 0x4C — NLDO5_SLP_VSEL {#0x4c--nldo5_slp_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | NLDO5_SLP_VSEL NLDO5_SLP_VSEL: NLDO5 sélection de tension du mode SLEEP, 0.5V~3.4V(step=12.5mV). Le décode des bits de détail affiché dans la feuille appelée "Décoder".La valeur par défaut est définie par OTP. |

### 0x4D — PLDO_IMAX {#0x4d--pldo_imax}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | RESV RESV:Réserve |
| 5 | RW | 0x0 | PLDO6_IMAX PLDO6_IMAX: PLDO6 réglage de la limite de courant 0: normale, 1: 130% de la valeur normale |
| 4 | RW | 0x0 | PLDO5_IMAX PLDO5_IMAX: PLDO5 réglage de la limite de courant 0: normale, 1: 130% de la valeur normale |
| 3 | RW | 0x0 | PLDO4_IMAX PLDO4_IMAX: PLDO4 réglage de la limite de courant 0: normale, 1: 130% de la valeur normale |
| 2 | RW | 0x0 | PLDO3_IMAX PLDO3_IMAX: PLDO3 réglage de la limite de courant 0: normale, 1: 130% de la valeur normale |
| 1 | RW | 0x0 | PLDO2_IMAX PLDO2_IMAX: PLDO2 réglage de la limite de courant 0: normale, 1: 130% de la valeur normale |
| 0 | RW | 0x0 | PLDO1_IMAX PLDO1_IMAX: PLDO1 réglage de la limite de courant 0: normale, 1: 130% de la valeur normale |

### 0x4E — PLDO1_ON_VSEL {#0x4e--pldo1_on_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO1_ON_VSEL PLDO1_ON_VSEL: sélection de tension en mode actif PLDO1, 0.5V~3.4V(step=12.5mV). Le décode des bits de détail affiché dans la feuille appelée "Décoder".La valeur par défaut est définie par OTP. |

### 0x4F — PLDO2_ON_VSEL {#0x4f--pldo2_on_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO2_ON_VSEL PLDO2_ON_VSEL: sélection de tension en mode actif PLDO2, 0.5V~3.4V(step=12.5mV). Le décode des bits de détail affiché dans la feuille appelée "Décoder".La valeur par défaut est définie par OTP. |

### 0x50 — PLDO3_ON_VSEL {#0x50--pldo3_on_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO3_ON_VSEL PLDO3_ON_VSEL: sélection de tension en mode actif PLDO3, 0.5V~3.4V(step=12.5mV). Le décode des bits de détail affiché dans la feuille appelée "Décoder".La valeur par défaut est définie par OTP. |

### 0x51 — PLDO4_ON_VSEL {#0x51--pldo4_on_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO4_ON_VSEL PLDO4_ON_VSEL: sélection de tension en mode actif PLDO4, 0.5V~3.4V(step=12.5mV). Le décode des bits de détail affiché dans la feuille appelée "Décoder".La valeur par défaut est définie par OTP. |

### 0x52 — PLDO5_ON_VSEL {#0x52--pldo5_on_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO5_ON_VSEL PLDO5_ON_VSEL: sélection de tension en mode actif PLDO5, 0.5V~3.4V(step=12.5mV). Le décode des bits de détail affiché dans la feuille appelée "Décoder".La valeur par défaut est définie par OTP. |

### 0x53 — PLDO6_ON_VSEL {#0x53--pldo6_on_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO6_ON_VSEL PLDO6_ON_VSEL: sélection de tension en mode actif PLDO6, 0.5V~3.4V(step=12.5mV). Le décode des bits de détail affiché dans la feuille appelée "Décoder".La valeur par défaut est définie par OTP. |

### 0x54 — PLDO1_SLP_VSEL {#0x54--pldo1_slp_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO1_ON_VSEL PLDO1_ON_VSEL: PLDO1 sélection de tension du mode SLEEP, 0.5V~3.4V(step=12.5mV). Le décode des bits de détail affiché dans la feuille appelée "Décoder".La valeur par défaut est définie par OTP. |

### 0x55 — PLDO2_SLP_VSEL {#0x55--pldo2_slp_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO2_ON_VSEL PLDO2_ON_VSEL: PLDO2 sélection de tension du mode SLEEP, 0.5V~3.4V(step=12.5mV). Le décode des bits de détail affiché dans la feuille appelée "Décoder".La valeur par défaut est définie par OTP. |

### 0x56 — PLDO3_SLP_VSEL {#0x56--pldo3_slp_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO3_ON_VSEL PLDO3_ON_VSEL: PLDO3 sélection de tension du mode SLEEP, 0.5V~3.4V(step=12.5mV). Le décode des bits de détail affiché dans la feuille appelée "Décoder".La valeur par défaut est définie par OTP. |

### 0x57 — PLDO4_SLP_VSEL {#0x57--pldo4_slp_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO4_ON_VSEL PLDO4_ON_VSEL: PLDO4 sélection de tension du mode SLEEP, 0.5V~3.4V(step=12.5mV). Le décode des bits de détail affiché dans la feuille appelée "Décoder".La valeur par défaut est définie par OTP. |

### 0x58 — PLDO5_SLP_VSEL {#0x58--pldo5_slp_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO5_ON_VSEL PLDO5_ON_VSEL: PLDO5 sélection de tension du mode SLEEP, 0.5V~3.4V(step=12.5mV). Le décode des bits de détail affiché dans la feuille appelée "Décoder".La valeur par défaut est définie par OTP. |

### 0x59 — PLDO6_SLP_VSEL {#0x59--pldo6_slp_vsel}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | OTP | PLDO6_ON_VSEL PLDO6_ON_VSEL: PLDO6 sélection de tension du mode SLEEP, 0.5V~3.4V(step=12.5mV). Le décode des bits de détail affiché dans la feuille appelée "Décoder".La valeur par défaut est définie par OTP. |

### 0x5A — CHIP_VER {#0x5a--chip_ver}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RO | 0x80 | CHIP_NAME&lt;11:4&gt; CHIP_NAME&lt;11:4&gt;: RK806 |

### 0x5B — CHIP_VER {#0x5b--chip_ver}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:4 | RO | 0x6 | CHIP_NAME&lt;3:0&gt; CHIP_NAME&lt;3:0&gt;: RK806 |
| 3:0 | RO | 0x2 | CHIP_VER&lt;3:0&gt; CHIP_VER&lt;3:0&gt; :Version CHIP |

### 0x5C — OTP_VER {#0x5c--otp_ver}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:4 | RO | 0x0 | RESV RESV:Réserve |
| 3:0 | RO | OTP | OTP_VER&lt;3:0&gt; OTP_VER&lt;3:0&gt;: version OTP |

### 0x5D — SYS_STS {#0x5d--sys_sts}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RO | 0x0 | PWRON_STS PWRON_STS : statut de la clé PWRON 0 : PWRON non appuyer sur le bouton 1:PWRON appuyé |
| 6 | RO | 0x0 | VDC_STS VDC_STS: 0:niveau bas; 1:niveau élevé |
| 5 | RO | 0x0 | VB_UV_STS VB_UV_STS: VCC1 sous l'état de verrouillage de tension (système de coupure si le bit=1) |
| 4 | RO | 0x0 | VB_LO_STS VB_LO_STS: État de basse tension de la batterie 0: VCC1&gt;VB_LO_SEL 1: VCC1&lt;VB_LO_SEL |
| 3 | RO | 0x0 | HOTDIE_STS HOTDIE_STS: Avertissement à chaud |
| 2 | RO | 0x0 | TSD_STS TSD_STS: Arrêt thermique |
| 1 | RO | 0x0 | RESV RESV:Réserve |
| 0 | RO | 0x0 | VB_OV_STS VB_OV_STS: SYS OV se produit |

### 0x5E — SYS_CFG0 {#0x5e--sys_cfg0}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | VB_UV_DLY VB_UV_DLY: VCC1 sous tension, arrêt du système temps d'efficacité 0:5us 1:50us |
| 6:4 | RW | 0x0 | VB_UV_SEL VB_UV_SEL: : système d'arrêt de la tension sélection 000~111:2.7v~3.4v |
| 3 | RW | 0x1 | VB_LO_ACT VB_LO_ACT: VCC1 action faible 0: système d'arrêt 1: insert interruption |
| 2:0 | RW | 0x4 | VB_LO_SEL VB_LO_SEL: VCC1 seuil de basse tension 000~111: 2.8V~ 3.5V, step=100mV |

### 0x5F — SYS_CFG1 {#0x5f--sys_cfg1}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | ABNORDET_ENB ABNORDET_ENB: activation anormale 0:Activation 1:Disable |
| 6 | RW | 0x0 | TSD_TEMP TSD_TEMP: TSD_TEMP: Seuil de tempérance d'arrêt thermique 0: 140°C; 1: 160°C |
| 5:4 | RW | 0x0 | HOTDIE_TEMP HOTDIE_TEMP: Seuil de température à chaud 00:85°C 01:95°C 10:105°C 11:115°C |
| 3 | RW | 0x0 | SYS_OV_SD_EN SYS_OV_SD_EN: Coupez le BUCK1~10 si l'OV VCC1 se produit 0:Désactiver 1:Enable |
| 2 | RW | 0x0 | SYS_OV_SD_DLY_SEL SYS_OV_SD_DLY_SEL: sélection de temps de temps de référence pour les VOS 0: 8uS 1:30uS |
| 1:0 | RW | 0x0 | DLY_ABN_SHORT DLY_ABN_SHORT: retard de détection abormique 00:x1 01:x0.875 10:x0.75 11:x0.625 |

### 0x61 — SYS_OPTION {#0x61--sys_option}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0  | VBUVLOCK_EN VBUVLOCK_EN: Verrouiller les UV après le démarrage 0:Disable 1:Activable |
| 6 | RW | 0x0 | BG_PW_SEL BG_PW_SEL : Alimentation interne sélectionner 0:VCCRTC 1:LDO3V |
| 5:4 | RW | 0x0 | VCCXDET_DIS VCCXDET_DIS:OVP/UVLO/ VB_LO action de la fonction pour 00:VCCA,VCC1,VCC2 01: VCCA, VCC2 10:VCCA,VCC1 11: VCCA |
| 3 | RW | 0x0 | RESV RESV:Réserve |
| 2 | RW | 0x0 | TDLY_ABN_LONG TDLY_ABN_LONG: retard de détection anormal 0: x1 1:x1,5 |
| 1 | RW | 0x0 | 2M_ENB2 2M_ENB2: sortie numérique 2MHz force horloge activer 0:Activable 1:Disable |
| 0 | RW | 0x0 | 32K_ENB 32K_ENB: la force de l'horloge de 32KHz enclenche 0:Activable 1:Disable |

### 0x62 — PWRCTRL_CONFIG0 {#0x62--pwrctrl_config0}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x1 | PWRCTRL2_POL PWRCTRL2_POL: PWRCTRL2 pin polarité 0: faible actif 1: élevé actif |
| 6:4 | RW | 0x0 | PWRCTRL2_FUN PWRCTRL2_FUN: PWRCTRL2 sélection de la fonction pin:(Note: Avec cette fonction sélectionnée, le RK806 a besoin de 100us pour répondre.) 000:aucun effet 001:fonction de sommeil:Si l'effet pin PWRCTRL2 va à l'état SLEEP, Si PWRCTRL2 pin aucun effet sortie SLEEP état 010:shutdown fonction:Si PWRCTRL2 pin effet arrêt PMIC 011:redémarrage fonction: Si PWRCTRL2 pin effet redémarrer PMIC 100:tension sélectionner fonction:Si PWRCTRL2 pin effet puis tourner l'alimentation du groupe n à la valeur de XX_SLP_VSEL , Si la broche PWRCTRL2 n'a aucun effet, tournez l'alimentation du groupe n à la valeur de la XX_ON_VSEL (Note : Le registre XX_VSEL_CTR_SEL doit être réinitialisé avant que PWRCTRL2_FUN ne quitte la fonction de sélection de tension) 101:GPIO. |
| 3 | RW | 0x1 | PWRCTRL1_POL PWRCTRL1_POL: PWRCTRL1 pin polarité 0: faible actif 1: élevé actif |
| 2:0 | RW | 0x0 | PWRCTRL1_FUN PWRCTRL1_FUN:PWRCTRL1 sélection de la fonction pin:(Note: Avec cette fonction sélectionnée, le RK806 a besoin de 100us pour répondre.) 000:aucun effet 001:fonction de sommeil:Si l'effet pin PWRCTRL1 va à l'état SLEEP, Si PWRCTRL1 pin aucun effet sortie SLEEP état 010:shutdown fonction:Si PWRCTRL1 pin effet arrêt PMIC 011:redémarrage fonction: Si PWRCTRL1 pin effet redémarrer PHIC 100:fonction régulateur de tension:Si PWRCTRL1 en vigueur, puis tourner l'alimentation du groupe n à la valeur de XX_SLP_VSEL , Si la broche PWRCTRL1 n'a aucun effet, tournez l'alimentation du groupe n à la valeur de la XX_ON_VSEL (Note : Le registre XX_VSEL_CTR_SEL doit être réinitialisé avant que PWRCTRL1_FUN ne quitte la fonction de sélection de tension) 101:GPIO. |

### 0x63 — PWRCTRL_CONFIG1 {#0x63--pwrctrl_config1}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:4 | RW | 0x0 | RESV RESV:Réserve |
| 3 | RW | 0x1 | PWRCTRL3_POL PWRCTRL3_POL: PWRCTRL3 pin polarité 0: faible actif 1: élevé actif |
| 2:0 | RW | 0x0 | PWRCTRL3_FUN PWRCTRL3_FUN:PWRCTRL3 sélection de la fonction pin:(Note: Avec cette fonction sélectionnée, le RK806 a besoin de 100us pour répondre.) 000:aucun effet 001:fonction de sommeil:Si l'effet pin PWRCTRL3 va à l'état SLEEP, Si PWRCTRL3 pin aucun effet sortie SLEEP état 010:shutdown fonction:If PWRCTRL3 pin effet arrêt PMIC 011:redémarrage fonction: Si PWRCTRL3 pin effet redémarrer PHIC 100:fonction régulateur de tension:Si PWRCTRL3 pin effet puis tourner l'alimentation du groupe n à la valeur de XX_SLP_VSEL , Si la broche PWRCTRL3 n'a aucun effet, tournez l'alimentation du groupe n à la valeur de la XX_ON_VSEL (Note : Le registre XX_VSEL_CTR_SEL doit être réinitialisé avant que PWRCTRL3_FUN ne quitte la fonction de sélection de tension) 101:GPIO. |

### 0x64 — VSEL_CTR_SEL0 {#0x64--vsel_ctr_sel0}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | BUCK2_DVS_CTR_SEL BUCK2_DVS_CTR_SEL: La puissance est contrôlée par la broche PWRCRTL(1~3) 00:aucun effet: registre d'écriture pour régler la tension 01:commandé par DVS_START1:registre d'écriture ne peut pas régler la tension, sauf DVS_START1 écrire -1 ):commandé par DVS_START2:registre d'écriture ne peut pas régler la tension, sauf DVS_START2 écrire - - 11:commandé par DVS_START3:write registre ne peut pas régler la tension, sauf DVS_START3 écrire - |
| 5:4 | RW | 0x0 | BUCK2_VSEL_CTR_SEL BUCK2_VSEL_CTR_SEL: 00:aucun effet 01:commandé par PWRCTRL1:(le contrôle du signal PWRCTRL1 O_BUCK2_VSEL selection BUCK2_ON_VSEL ou BUCK2_SLP_VSEL , et O_ BUCK2_EN selection BUCK2_EN ou BUCK2_SLP_EN) 10:commandé par PWRCTRL2:(la PWRCTRL2 contrôle de signal O_BUCK2_VSEL sélectionner BUCK2_ON_VSEL ou BUCK2_SLP_VSEL , et O_ BUCK2_EN sélectionner BUCK2_EN ou BUCK2_SLP_EN) 11:commandé par PWRCTRL3:(le S PWRCTRL3 contrôle de signal O_BUCK2_VSEL sélectionner BUCK2_ON_VSEL ou BUCK2_SLP_VSEL , et O_ BUCK2_EN sélectionner BUCK2_EN ou BUCK2_SLP_EN) NOTE:Aussitôt que vous entrez en mode SLEEP, tous les canaux O_XX_VSEL sont coupés en SLP_VSEL , il en va de même pour O_XX_EN |
| 3:2 | RW | 0x0 | BUCK1_DVS_CTR_SEL BUCK1_DVS_CTR_SEL: La puissance est contrôlée par la broche PWRCRTL (1~3) 00:aucun effet: registre d'écriture pour régler la tension 01:commandé par DVS_START1:registre d'écriture ne peut pas régler la tension, sauf DVS_START1 écrire -1 - 10:commandé par DVS_START2:registre d'écriture ne peut pas régler la tension, sauf DVS_START2 écrire - - 11:commandé par DVS_START3:write registre ne peut pas régler la tension, sauf DVS_START3 écrire - |
| 1:0 | RW | 0x0 | BUCK1_VSEL_CTR_SEL BUCK1_ VSEL _CTR_SEL: 00:aucun effet 01:commandé par PWRCTRL1:(le contrôle du signal PWRCTRL1 O_BUCK1_VSEL selection BUCK1_ON_VSEL ou BUCK1_SLP_VSEL , et O_ BUCK1_EN selection BUCK1_EN ou BUCK1_SLP_EN) 10:commandé par PWRCTRL2:(le contrôle de signal PWRCTRL2 O_BUCK1_VSEL sélectionner BUCK1_ON_VSEL ou BUCK1_SLP_VSEL , et O_ BUCK1_EN sélectionner BUCK1_EN ou BUCK1_SLP_EN) 11: contrôlé par PWRCTRL3:(le contrôle de signal S PWRCTRL3 O_BUCK1_VSEL sélectionner BUCK1_ON_VSEL ou BUCK1_SLP_VSEL , et O_ BUCK1_EN sélectionner BUCK1_EN ou BUCK1_SLP_EN) NOTE:Aussitôt que vous entrez en mode SLEEP, tous les canaux O_XX_VSEL sont coupés à SLP_VSEL , il en va de même pour O_XX_EN |

### 0x65 — VSEL _CTR_SEL1 {#0x65--vsel-_ctr_sel1}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | BUCK4_DVS_CTR_SEL BUCK4_DVS_CTR_SEL: La puissance est contrôlée par la broche PWRCRTL (1~3) 00:aucun effet: registre d'écriture pour régler la tension 01:commandé par DVS_START1:registre d'écriture ne peut pas régler la tension, sauf DVS_START1 écrire -1 - 10:commandé par DVS_START2:registre d'écriture ne peut pas régler la tension, sauf DVS_START2 écrire - - 11:commandé par DVS_START3:write registre ne peut pas régler la tension, sauf DVS_START3 écrire - |
| 5:4 | RW | 0x0 | BUCK4_VSEL_CTR_SEL BUCK4_ VSEL _CTR_SEL: 00:aucun effet 01:commandé par PWRCTRL1:(le contrôle du signal PWRCTRL1 O_BUCK4_VSEL selection BUCK4_ON_VSEL ou BUCK4_SLP_VSEL , et O_ BUCK4_EN selection BUCK4_EN ou BUCK4_SLP_EN) 10:commandé par PWRCTRL2:(le contrôle de signal PWRCTRL2 O_BUCK4_VSEL sélectionner BUCK4_ON_VSEL ou BUCK4_SLP_VSEL , et O_ BUCK4_EN sélectionner BUCK4_EN ou BUCK4_SLP_EN) 11: contrôlé par PWRCTRL3:(le contrôle de signal S PWRCTRL3 O_BUCK4_VSEL sélectionner BUCK4_ON_VSEL ou BUCK4_SLP_VSEL , et O_ BUCK4_EN sélectionner BUCK4_EN ou BUCK2_SLP_EN) NOTE:Aussitôt que vous entrez en mode SLEEP, tous les canaux O_XX_VSEL sont coupés à SLP_VSEL , il en va de même pour O_XX_EN \ |
| 3:2 | RW | 0x0 | BUCK3_DVS_CTR_SEL BUCK3_DVS_CTR_SEL: La puissance est contrôlée par la broche PWRCRTL (1~3) 00:aucun effet: registre d'écriture pour régler la tension 01:commandé par DVS_START1:registre d'écriture ne peut pas régler la tension, sauf DVS_START1 écrire -1 - 10:commandé par DVS_START2:registre d'écriture ne peut pas régler la tension, sauf DVS_START2 écrire - - 11:commandé par DVS_START3:write registre ne peut pas régler la tension, sauf DVS_START3 écrire - |
| 1:0 | RW | 0x0 | BUCK3_VSEL_CTR_SEL BUCK3_ VSEL _CTR_SEL: 00:aucun effet 01:commandé par PWRCTRL1:(le contrôle du signal PWRCTRL1 O_BUCK3_VSEL selection BUCK3_ON_VSEL ou BUCK3_SLP_VSEL , et O_ BUCK3_EN selection BUCK3_EN ou BUCK3_SLP_EN) 10:commandé par PWRCTRL2:(le contrôle de signal PWRCTRL2 O_BUCK3_VSEL sélectionner BUCK3_ON_VSEL ou BUCK3_SLP_VSEL , et O_ BUCK3_EN sélectionner BUCK3_EN ou BUCK3_SLP_EN) 11: contrôlé par PWRCTRL3:(le contrôle de signal S PWRCTRL3 O_BUCK3_VSEL sélectionner BUCK3_ON_VSEL ou BUCK3_SLP_VSEL , et O_ BUCK3_EN sélectionner BUCK3_EN ou BUCK3_SLP_EN) NOTE:Aussitôt que vous entrez en mode SLEEP, tous les canaux O_XX_VSEL sont coupés à SLP_VSEL , il en va de même pour O_XX_EN |

### 0x66 — VSEL_CTR_SEL2 {#0x66--vsel_ctr_sel2}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | BUCK6_DVS_CTR_SEL BUCK6_DVS_CTR_SEL: La puissance est contrôlée par la broche PWRCRTL (1~3) 00:aucun effet: registre d'écriture pour régler la tension 01:commandé par DVS_START1:registre d'écriture ne peut pas régler la tension, sauf DVS_START1 écrire -1 - 10:commandé par DVS_START2:registre d'écriture ne peut pas régler la tension, sauf DVS_START2 écrire - - 11:commandé par DVS_START3:write registre ne peut pas régler la tension, sauf DVS_START3 écrire - |
| 5:4 | RW | 0x0 | BUCK6_VSEL_CTR_SEL BUCK6_ VSEL _CTR_SEL: 00:aucun effet 01:commandé par PWRCTRL1:(le contrôle du signal PWRCTRL1 O_BUCK6_VSEL selection BUCK6_ON_VSEL ou BUCK6_SLP_VSEL , et O_ BUCK6_EN selection BUCK6_EN ou BUCK6_SLP_EN) 10:commandé par PWRCTRL2:(le contrôle de signal PWRCTRL2 O_BUCK6_VSEL sélectionner BUCK6_ON_VSEL ou BUCK6_SLP_VSEL , et O_ BUCK6_EN sélectionner BUCK6_EN ou BUCK6_SLP_EN) 11: contrôlé par PWRCTRL3:(le contrôle de signal S PWRCTRL3 O_BUCK6_VSEL sélectionner BUCK6_ON_VSEL ou BUCK6_SLP_VSEL , et O_ BUCK6_EN sélectionner BUCK6_EN ou BUCK6_SLP_EN) NOTE:Aussitôt que vous entrez en mode SLEEP, tous les canaux O_XX_VSEL sont coupés à SLP_VSEL , il en va de même pour O_XX_EN |
| 3:2 | RW | 0x0 | BUCK5_DVS_CTR_SEL BUCK5_DVS_CTR_SEL: La puissance est contrôlée par la broche PWRCRTL (1~3) 00:aucun effet: registre d'écriture pour régler la tension 01:commandé par DVS_START1:registre d'écriture ne peut pas régler la tension, sauf DVS_START1 écrire -1 - 10:commandé par DVS_START2:registre d'écriture ne peut pas régler la tension, sauf DVS_START2 écrire - - 11:commandé par DVS_START3:write registre ne peut pas régler la tension, sauf DVS_START3 écrire - |
| 1:0 | RW | 0x0 | BUCK5_VSEL_CTR_SEL BUCK5_VSEL_CTR_SEL: 00:aucun effet 01:commandé par PWRCTRL1:(le contrôle du signal PWRCTRL1 O_BUCK5_VSEL selection BUCK5_ON_VSEL ou BUCK5_SLP_VSEL , et O_ BUCK5_EN selection BUCK5_EN ou BUCK5_SLP_EN) 10:commandé par PWRCTRL2:(la PWRCTRL2 contrôle de signal O_BUCK5_VSEL sélectionner BUCK5_ON_VSEL ou BUCK5_SLP_VSEL , et O_ BUCK5_EN sélectionner BUCK5_EN ou BUCK5_SLP_EN) 11:commandé par PWRCTRL3:(le S PWRCTRL3 contrôle de signal O_BUCK5_VSEL sélectionner BUCK5_ON_VSEL ou BUCK5_SLP_VSEL , et O_ BUCK5_EN sélectionner BUCK5_EN ou BUCK5_SLP_EN) NOTE:Aussitôt que vous entrez en mode SLEEP, tous les canaux O_XX_VSEL sont coupés en SLP_VSEL , il en va de même pour O_XX_EN |

### 0x67 — VSEL_CTR_SEL3 {#0x67--vsel_ctr_sel3}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | BUCK8_DVS_CTR_SEL BUCK8_DVS_CTR_SEL: La puissance est contrôlée par la broche PWRCRTL (1~3) 00:aucun effet: registre d'écriture pour régler la tension 01:commandé par DVS_START1:registre d'écriture ne peut pas régler la tension, sauf DVS_START1 écrire -1 - 10:commandé par DVS_START2:registre d'écriture ne peut pas régler la tension, sauf DVS_START2 écrire - - 11:commandé par DVS_START3:write registre ne peut pas régler la tension, sauf DVS_START3 écrire - |
| 5:4 | RW | 0x0 | BUCK8_VSEL_CTR_SEL BUCK8_VSEL_CTR_SEL: 00:aucun effet 01:commandé par PWRCTRL1:(le contrôle du signal PWRCTRL1 O_BUCK8_VSEL selection BUCK8_ON_VSEL ou BUCK8_SLP_VSEL , et O_ BUCK8_EN selection BUCK8_EN ou BUCK8_SLP_EN) 10:commandé par PWRCTRL2:(la PWRCTRL2 contrôle de signal O_BUCK8_VSEL sélectionner BUCK8_ON_VSEL ou BUCK8_SLP_VSEL , et O_ BUCK8_EN sélectionner BUCK8_EN ou BUCK8_SLP_EN) 11:commandé par PWRCTRL3:(le S PWRCTRL3 contrôle de signal O_BUCK8_VSEL sélectionner BUCK8_ON_VSEL ou BUCK8_SLP_VSEL , et O_ BUCK8_EN sélectionner BUCK8_EN ou BUCK8_SLP_EN) NOTE:Aussitôt que vous entrez en mode SLEEP, tous les canaux O_XX_VSEL sont coupés en SLP_VSEL , il en va de même pour O_XX_EN |
| 3:2 | RW | 0x0 | BUCK7_DVS_CTR_SEL BUCK7_DVS_CTR_SEL: La puissance est contrôlée par la broche PWRCRTL (1~3) 00:aucun effet: registre d'écriture pour régler la tension 01:commandé par DVS_START1:registre d'écriture ne peut pas régler la tension, sauf DVS_START1 écrire -1 - 10:commandé par DVS_START2:registre d'écriture ne peut pas régler la tension, sauf DVS_START2 écrire - - 11:commandé par DVS_START3:write registre ne peut pas régler la tension, sauf DVS_START3 écrire - |
| 1:0 | RW | 0x0 | BUCK7_VSEL_CTR_SEL BUCK7_VSE _CTR_SEL: 00:aucun effet 01:commandé par PWRCTRL1:(le contrôle du signal PWRCTRL1 O_BUCK7_VSEL selection BUCK7_ON_VSEL ou BUCK7_SLP_VSEL , et O_ BUCK7_EN selection BUCK7_EN ou BUCK7_SLP_EN) 10:commandé par PWRCTRL2:(le contrôle de signal PWRCTRL2 O_BUCK7_VSEL sélectionner BUCK7_ON_VSEL ou BUCK7_SLP_VSEL , et O_ BUCK7_EN sélectionner BUCK7_EN ou BUCK7_SLP_EN) 11: contrôlé par PWRCTRL3:(le contrôle de signal S PWRCTRL3 O_BUCK7_VSEL sélectionner BUCK7_ON_VSEL ou BUCK7_SLP_VSEL , et O_ BUCK7_EN sélectionner BUCK7_EN ou BUCK7_SLP_EN) NOTE:Aussitôt que vous entrez en mode SLEEP, tous les canaux O_XX_VSEL sont coupés à SLP_VSEL , il en va de même pour O_XX_EN |

### 0x68 — VSEL_CTR_SEL4 {#0x68--vsel_ctr_sel4}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | BUCK10_DVS_CTR_SEL BUCK10_DVS_CTR_SEL: La puissance est contrôlée par la broche PWRCRTL (1~3) 00:aucun effet: registre d'écriture pour régler la tension 01:commandé par DVS_START1:registre d'écriture ne peut pas régler la tension, sauf DVS_START1 écrire -1 - 10:commandé par DVS_START2:registre d'écriture ne peut pas régler la tension, sauf DVS_START2 écrire - - 11:commandé par DVS_START3:write registre ne peut pas régler la tension, sauf DVS_START3 écrire - |
| 5:4 | RW | 0x0 | BUCK10_VSEL_CTR_SEL BUCK10_VSEL_CTR_SEL: 00:aucun effet 01:commandé par PWRCTRL1:(le contrôle du signal PWRCTRL1 O_BUCK10_VSEL selection BUCK10_ON_VSEL ou BUCK10_SLP_VSEL , et O_ BUCK10_EN selection BUCK10_EN ou BUCK10_SLP_EN) 10:commandé par PWRCTRL2:(la PWRCTRL2 contrôle de signal O_BUCK10_VSEL sélectionner BUCK10_ON_VSEL ou BUCK10_SLP_VSEL , et O_ BUCK10_EN sélectionner BUCK10_EN ou BUCK10_SLP_EN) 11:commandé par PWRCTRL3:(le S PWRCTRL3 contrôle de signal O_BUCK10_VSEL sélectionner BUCK10_ON_VSEL ou BUCK10_SLP_VSEL , et O_ BUCK10_EN sélectionner BUCK10_EN ou BUCK10_SLP_EN) NOTE:Aussitôt que vous entrez en mode SLEEP, tous les canaux O_XX_VSEL sont coupés en SLP_VSEL , il en va de même pour O_XX_EN |
| 3:2 | RW | 0x0 | BUCK9_DVS_CTR_SEL BUCK9_DVS_CTR_SEL: La puissance est contrôlée par la broche PWRCRTL (1~3) 00:aucun effet: registre d'écriture pour régler la tension 01:commandé par DVS_START1:registre d'écriture ne peut pas régler la tension, sauf DVS_START1 écrire -1 - 10:commandé par DVS_START2:registre d'écriture ne peut pas régler la tension, sauf DVS_START2 écrire - - 11:commandé par DVS_START3:write registre ne peut pas régler la tension, sauf DVS_START3 écrire - |
| 1:0 | RW | 0x0 | BUCK9_VSEL_CTR_SEL BUCK9_VSEL_CTR_SEL: 00:aucun effet 01:commandé par PWRCTRL1:(le contrôle du signal PWRCTRL1 O_BUCK9_VSEL selection BUCK9_ON_VSEL ou BUCK9_SLP_VSEL , et O_ BUCK9_EN selection BUCK9_EN ou BUCK9_SLP_EN) 10:commandé par PWRCTRL2:(la PWRCTRL2 contrôle de signal O_BUCK9_VSEL sélectionner BUCK9_ON_VSEL ou BUCK9_SLP_VSEL , et O_ BUCK9_EN sélectionner BUCK9_EN ou BUCK9_SLP_EN) 11:commandé par PWRCTRL3:(le S PWRCTRL3 contrôle de signal O_BUCK9_VSEL sélectionner BUCK9_ON_VSEL ou BUCK9_SLP_VSEL , et O_ BUCK9_EN sélectionner BUCK9_EN ou BUCK9_SLP_EN) NOTE:Aussitôt que vous entrez en mode SLEEP, tous les canaux O_XX_VSEL sont coupés en SLP_VSEL , il en va de même pour O_XX_EN |

### 0x69 — VSEL_CTR_SEL5 {#0x69--vsel_ctr_sel5}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | NLDO2_DVS_CTR_SEL NLDO2_DVS_CTR_SEL: La puissance est contrôlée par la broche PWRCRTL (1~3) 00:aucun effet: registre d'écriture pour régler la tension 01:commandé par DVS_START1:registre d'écriture ne peut pas régler la tension, sauf DVS_START1 écrire -1 - 10:commandé par DVS_START2:registre d'écriture ne peut pas régler la tension, sauf DVS_START2 écrire - - 11:commandé par DVS_START3:write registre ne peut pas régler la tension, sauf DVS_START3 écrire - |
| 5:4 | RW | 0x0 | NLDO2_VSEL_CTR_SEL NLDO2_VSEL_CTR_SEL: 00: aucun effet 01:commandé par PWRCRTL:(le contrôle de signal PWRCRTL1 O_ NLDO2_VSEL selection NLDO2_ON_VSEL ou NLDO2_SLP_VSEL , et O_ NLDO2_EN selection NLDO2_EN ou NLDO2_SLP_EN) 10:commandé par PWRCRTL2:(la Contrôle du signal PWRCRTL2 O_ NLDO2_VSEL sélectionner O_ NLDO2_VSEL ou NLDO2_SLP_VSEL , et O_ NLDO2_EN sélectionner NLDO2_EN ou NLDO2_SLP_EN) 11:commandé par PWRCRTL3:(le contrôle du signal PWRCRTL3 O_ NLDO2_VSEL sélectionner NLDO2_ON_VSEL ou NLDO2_SLP_VSEL , et O_ NLDO2_EN sélectionner NLDO2_EN ou NLDO2_SLP_EN) NOTE:Par rapport à quelle broche la sélection est contrôlée par, dès que vous entrez en mode SLEEP, tous les canaux O_XX_VSEL sont coupés à SLP_VSEL , il en va de même pour O_XX_EN |
| 3:2 | RW | 0x0 | NLDO1_DVS_CTR_SEL NLDO1_DVS_CTR_SEL: La puissance est contrôlée par la broche PWRCRTL(1~3) 00:aucun effet: registre d'écriture pour régler la tension 01:commandé par DVS_START1:registre d'écriture ne peut pas régler la tension, sauf DVS_START1 écrire -1 ):commandé par DVS_START2:registre d'écriture ne peut pas régler la tension, sauf DVS_START2 écrire - - 11:commandé par DVS_START3:write registre ne peut pas régler la tension, sauf DVS_START3 écrire - |
| 1:0 | RW | 0x0 | NLDO1_VSEL_CTR_SEL NLDO1_VSEL_CTR_SEL: 00:aucun effet 01:commandé par PWRCRTL1:(le contrôle du signal PWRCRTL1 O_ NLDO1_VSEL selection NLDO1_ON_VSEL ou NLDO1_SLP_VSEL , et O_ NLDO1_EN selection NLDO1_EN ou NLDO1_SLP_EN) 10:commandé par PWRCRTL2:(le contrôle de signal PWRCRTL2 O_ NLDO1_VSEL sélectionner O_ NLDO1_VSEL ou NLDO1_SLP_VSEL , et O_ NLDO1_EN sélectionner NLDO1_EN ou NLDO1_SLP_EN) 11: contrôlé par PWRCRTL3:(le contrôle de signal PWRCRTL3 O_ NLDO1_VSEL sélectionner NLDO1_ON_VSEL ou NLDO1_SLP_VSEL , et O_ NLDO1_EN sélectionner NLDO1_EN ou NLDO1_SLP_EN) NOTE:Aussitôt que vous entrez en mode SLEEP, tous les canaux O_XX_VSEL sont coupés à SLP_VSEL , il en va de même pour O_XX_EN |

### 0x6A — DVS_CTRL_SEL0 {#0x6a--dvs_ctrl_sel0}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | NLDO4_DVS_CTR_SEL NLDO4_DVS_CTR_SEL: La puissance est contrôlée par la broche PWRCRTL (1~3) 00:aucun effet: registre d'écriture pour régler la tension 01:commandé par DVS_START1:registre d'écriture ne peut pas régler la tension, sauf DVS_START1 écrire -1 - 10:commandé par DVS_START2:registre d'écriture ne peut pas régler la tension, sauf DVS_START2 écrire - - 11:commandé par DVS_START3:write registre ne peut pas régler la tension, sauf DVS_START3 écrire - |
| 5:4 | RW | 0x0 | NLDO4_VSEL_CTR_SEL NLDO4_VSEL_CTR_SEL: 00:aucun effet 01:commandé par PWRCRTL1:(le contrôle du signal PWRCRTL1 O_ NLDO4_VSEL selection NLDO4_ON_VSEL ou NLDO4_SLP_VSEL , et O_ NLDO4_EN selection NLDO4_EN ou NLDO4_SLP_EN) 10:commandé par PWRCRTL2:(le contrôle de signal PWRCRTL2 O_ NLDO4_VSEL sélectionner O_ NLDO4_VSEL ou NLDO4_SLP_VSEL , et O_ NLDO4_EN sélectionner NLDO4_EN ou NLDO4_SLP_EN) 11: contrôlé par PWRCRTL3:(le contrôle de signal PWRCRTL3 O_ NLDO4_VSEL sélectionner NLDO4_ON_VSEL ou NLDO4_SLP_VSEL , et O_ NLDO4_EN sélectionner NLDO4_EN ou NLDO4_SLP_EN) NOTE:Aussitôt que vous entrez en mode SLEEP, tous les canaux O_XX_VSEL sont coupés à SLP_VSEL , il en va de même pour O_XX_EN |
| 3:2 | RW | 0x0 | NLDO3_DVS_CTR_SEL NLDO3_DVS_CTR_SEL: La puissance est contrôlée par la broche PWRCRTL (1~3) 00:aucun effet: registre d'écriture pour régler la tension 01:commandé par DVS_START1:registre d'écriture ne peut pas régler la tension, sauf DVS_START1 écrire -1 - 10:commandé par DVS_START2:registre d'écriture ne peut pas régler la tension, sauf DVS_START2 écrire - - 11:commandé par DVS_START3:write registre ne peut pas régler la tension, sauf DVS_START3 écrire - |
| 1:0 | RW | 0x0 | NLDO3_VSEL_CTR_SEL NLDO3_VSEL_CTR_SEL: 00:aucun effet 01:commandé par PWRCRTL1:(le contrôle du signal PWRCRTL1 O_ NLDO3_VSEL selection NLDO3_ON_VSEL ou NLDO3_SLP_VSEL , et O_ NLDO1_EN selection NLDO3_EN ou NLDO3_SLP_EN) 10:commandé par PWRCRTL2:(le contrôle de signal PWRCRTL2 O_ NLDO3_VSEL sélectionner O_ NLDO3_VSEL ou NLDO3_SLP_VSEL , et O_ NLDO3_EN sélectionner NLDO3_EN ou NLDO3_SLP_EN) 11: contrôlé par PWRCRTL3:(le contrôle de signal PWRCRTL3 O_ NLDO3_VSEL sélectionner NLDO3_ON_VSEL ou NLDO3_SLP_VSEL , et O_ NLDO3_EN sélectionner NLDO3_EN ou NLDO3_SLP_EN) NOTE:Aussitôt que vous entrez en mode SLEEP, tous les canaux O_XX_VSEL sont coupés à SLP_VSEL , il en va de même pour O_XX_EN |

### 0x6B — DVS_CTRL_SEL1 {#0x6b--dvs_ctrl_sel1}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:4 | RW | 0x0 | RESV RESV:Réserve |
| 3:2 | RW | 0x0 | NLDO5_DVS_CTR_SEL NLDO5_DVS_CTR_SEL: La puissance est contrôlée par la broche PWRCRTL (1~3) 00:aucun effet: registre d'écriture pour régler la tension 01:commandé par DVS_START1:registre d'écriture ne peut pas régler la tension, sauf DVS_START1 écrire -1 - 10:commandé par DVS_START2:registre d'écriture ne peut pas régler la tension, sauf DVS_START2 écrire - - 11:commandé par DVS_START3:write registre ne peut pas régler la tension, sauf DVS_START3 écrire - |
| 1:0 | RW | 0x0 | NLDO5_VSEL_CTR_SEL NLDO5_VSEL_CTR_SEL: 00:aucun effet 01:commandé par PWRCRTL1:(le contrôle du signal PWRCRTL1 O_ NLDO5_VSEL selection NLDO5_ON_VSEL ou NLDO5_SLP_VSEL , et O_ NLDO5_EN selection NLDO5_EN ou NLDO5_SLP_EN) 10:commandé par PWRCRTL2:(le contrôle de signal PWRCRTL2 O_ NLDO5_VSEL sélectionner O_ NLDO5_VSEL ou NLDO5_SLP_VSEL , et O_ NLDO5_EN sélectionner NLDO5_EN ou NLDO5_SLP_EN) 11: contrôlé par PWRCRTL3:(le contrôle de signal PWRCRTL3 O_ NLDO5_VSEL sélectionner NLDO5_ON_VSEL ou NLDO5_SLP_VSEL , et O_ NLDO5_EN sélectionner NLDO5_EN ou NLDO5_SLP_EN) NOTE:Aussitôt que vous entrez en mode SLEEP, tous les canaux O_XX_VSEL sont coupés à SLP_VSEL , il en va de même pour O_XX_EN |

### 0x6C — DVS_CTRL_SEL2 {#0x6c--dvs_ctrl_sel2}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO2_DVS_CTR_SEL PLDO2_DVS_CTR_SEL: La puissance est contrôlée par la broche PWRCRTL (1~3) 00:aucun effet: registre d'écriture pour régler la tension 01:commandé par DVS_START1:registre d'écriture ne peut pas régler la tension, sauf DVS_START1 écrire -1 - 10:commandé par DVS_START2:registre d'écriture ne peut pas régler la tension, sauf DVS_START2 écrire - - 11:commandé par DVS_START3:write registre ne peut pas régler la tension, sauf DVS_START3 écrire - |
| 5:4 | RW | 0x0 | PLDO2_VSEL_CTR_SEL PLDO2_VSEL_CTR_SEL: 00:aucun effet 01:commandé par PWRCRTL1:(le contrôle du signal PWRCRTL1 O_ PLD02_VSEL selection PLDO2_ON_VSEL ou PLDO2_SLP_VSEL , et O_ PLDO2_EN selection PLDO2_EN ou PLDO2_SLP_EN) 10:commandé par PWRCRTL2:(le contrôle de signal PWRCRTL2 O_ PLDO2_VSEL sélectionner PLDO2_ON_VSEL ou PLDO2_SLP_VSEL , et O_ PLDO2_EN sélectionner PLDO2_EN ou PLDO2_SLP_EN) 11: contrôlé par PWRCRTL3:(le contrôle de signal PWRCRTL3 O_ PLDO2_VSEL sélectionner PLDO2_ON_VSEL ou PLDO2_SLP_VSEL , et O_ PLDO2_EN sélectionner PLDO2_EN ou PLDO2_SLP_EN) NOTE:Aussitôt que vous entrez en mode SLEEP, tous les canaux O_XX_VSEL sont coupés à SLP_VSEL , il en va de même pour O_XX_EN |
| 3:2 | RW | 0x0 | PLDO1_DVS_CTR_SEL PLDO1_DVS_CTR_SEL: La puissance est contrôlée par la broche PWRCRTL (1~3) 00:aucun effet: registre d'écriture pour régler la tension 01:commandé par DVS_START1:registre d'écriture ne peut pas régler la tension, sauf DVS_START1 écrire -1 - 10:commandé par DVS_START2:registre d'écriture ne peut pas régler la tension, sauf DVS_START2 écrire - - 11:commandé par DVS_START3:write registre ne peut pas régler la tension, sauf DVS_START3 écrire - |
| 1:0 | RW | 0x0 | PLDO1_VSEL_CTR_SEL PLDO1_VSEL_CTR_SEL: 00:aucun effet 01:commandé par PWRCRTL1:(le contrôle du signal PWRCRTL1 O_ PLD01_VSEL selection PLDO1_ON_VSEL ou PLDO1_SLP_VSEL , et O_ PLDO1_EN selection PLDO1_EN ou PLDO1_SLP_EN) 10:commandé par PWRCRTL2:(le contrôle de signal PWRCRTL2 O_ PLDO1_VSEL sélectionner PLDO1_ON_VSEL ou PLDO1_SLP_VSEL , et O_ PLDO1_EN sélectionner PLDO1_EN ou PLDO1_SLP_EN) 11: contrôlé par PWRCRTL3:(le contrôle de signal PWRCRTL3 O_ PLDO1_VSEL sélectionner PLDO1_ON_VSEL ou PLDO1_SLP_VSEL , et O_ PLDO1_EN sélectionner PLDO1_EN ou PLDO1_SLP_EN) NOTE:Aussitôt que vous entrez en mode SLEEP, tous les canaux O_XX_VSEL sont coupés à SLP_VSEL , il en va de même pour O_XX_EN |

### 0x6D — DVS_CTRL_SEL3 {#0x6d--dvs_ctrl_sel3}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO4_DVS_CTR_SEL PLDO4_DVS_CTR_SEL: La puissance est contrôlée par la broche PWRCRTL (1~3) 00:aucun effet: registre d'écriture pour régler la tension 01:commandé par DVS_START1:registre d'écriture ne peut pas régler la tension, sauf DVS_START1 écrire -1 - 10:commandé par DVS_START2:registre d'écriture ne peut pas régler la tension, sauf DVS_START2 écrire - - 11:commandé par DVS_START3:write registre ne peut pas régler la tension, sauf DVS_START3 écrire - |
| 5:4 | RW | 0x0 | PLDO4_VSEL_CTR_SEL PLDO4_VSEL_CTR_SEL: 00:aucun effet 01:commandé par PWRCRTL1:(le contrôle du signal PWRCRTL1 O_ PLD04_VSEL selection PLDO4_ON_VSEL ou PLDO4_SLP_VSEL , et O_ PLDO4_EN selection PLDO4_EN ou PLDO4_SLP_EN) 10:commandé par PWRCRTL2:(le contrôle de signal PWRCRTL2 O_ PLDO4_VSEL sélectionner PLDO4_ON_VSEL ou PLDO4_SLP_VSEL , et O_ PLDO4_EN sélectionner PLDO4_EN ou PLDO4_SLP_EN) 11: contrôlé par PWRCRTL3:(le contrôle de signal PWRCRTL3 O_ PLDO4_VSEL sélectionner PLDO4_ON_VSEL ou PLDO4_SLP_VSEL , et O_ PLDO4_EN sélectionner PLDO4_EN ou PLDO4_SLP_EN) NOTE:Aussitôt que vous entrez en mode SLEEP, tous les canaux O_XX_VSEL sont coupés à SLP_VSEL , il en va de même pour O_XX_EN |
| 3:2 | RW | 0x0 | PLDO3_DVS_CTR_SEL PLDO3_DVS_CTR_SEL: La puissance est contrôlée par la broche PWRCRTL (1~3) 00:aucun effet: registre d'écriture pour régler la tension 01:commandé par DVS_START1:registre d'écriture ne peut pas régler la tension, sauf DVS_START1 écrire -1 - 10:commandé par DVS_START2:registre d'écriture ne peut pas régler la tension, sauf DVS_START2 écrire - - 11:commandé par DVS_START3:write registre ne peut pas régler la tension, sauf DVS_START3 écrire - |
| 1:0 | RW | 0x0 | PLDO3_VSEL_CTR_SEL PLDO3_VSEL_CTR_SEL: 00:aucun effet 01:commandé par PWRCRTL1:(le contrôle du signal PWRCRTL1 O_ PLD03_VSEL selection PLDO3_ON_VSEL ou PLDO3_SLP_VSEL , et O_ PLDO3_EN selection PLDO3_EN ou PLDO3_SLP_EN) 10:commandé par PWRCRTL2:(le contrôle de signal PWRCRTL2 O_ PLDO3_VSEL sélectionner PLDO3_ON_VSEL ou PLDO3_SLP_VSEL , et O_ PLDO3_EN sélectionner PLDO3_EN ou PLDO3_SLP_EN) 11: contrôlé par PWRCRTL3:(le contrôle de signal PWRCRTL3 O_ PLDO3_VSEL sélectionner PLDO3_ON_VSEL ou PLDO3_SLP_VSEL , et O_ PLDO3_EN sélectionner PLDO3_EN ou PLDO3_SLP_EN) NOTE:Aussitôt que vous entrez en mode SLEEP, tous les canaux O_XX_VSEL sont coupés à SLP_VSEL , il en va de même pour O_XX_EN |

### 0x6E — DVS_CTRL_SEL4 {#0x6e--dvs_ctrl_sel4}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO6_DVS_CTR_SEL PLDO6_DVS_CTR_SEL: La puissance est contrôlée par la broche PWRCRTL (1~3) 00:aucun effet: registre d'écriture pour régler la tension 01:commandé par DVS_START1:registre d'écriture ne peut pas régler la tension, sauf DVS_START1 écrire -1 - 10:commandé par DVS_START2:registre d'écriture ne peut pas régler la tension, sauf DVS_START2 écrire - - 11:commandé par DVS_START3:write registre ne peut pas régler la tension, sauf DVS_START3 écrire - |
| 5:4 | RW | 0x0 | PLDO6_VSEL_CTR_SEL PLDO6_VSEL_CTR_SEL: 00:aucun effet 01:commandé par PWRCRTL1:(le contrôle du signal PWRCRTL1 O_ PLD02_VSEL selection PLDO6_ON_VSEL ou PLDO6_SLP_VSEL , et O_ PLDO2_EN selection PLDO6_EN ou PLDO6_SLP_EN) 10:commandé par PWRCRTL2:(le contrôle de signal PWRCRTL2 O_ PLDO6_VSEL sélectionner PLDO6_ON_VSEL ou PLDO6_SLP_VSEL , et O_ PLDO6_EN sélectionner PLDO6_EN ou PLDO6_SLP_EN) 11: contrôlé par PWRCRTL3:(le contrôle de signal PWRCRTL3 O_ PLDO6_VSEL sélectionner PLDO6_ON_VSEL ou PLDO6_SLP_VSEL , et O_ PLDO6_EN sélectionner PLDO6_EN ou PLDO6_SLP_EN) NOTE:Aussitôt que vous entrez en mode SLEEP, tous les canaux O_XX_VSEL sont coupés à SLP_VSEL , il en va de même pour O_XX_EN |
| 3:2 | RW | 0x0 | PLDO5_DVS_CTR_SEL PLDO5_DVS_CTR_SEL: La puissance est contrôlée par la broche PWRCRTL (1~3) 00:aucun effet: registre d'écriture pour régler la tension 01:commandé par DVS_START1:registre d'écriture ne peut pas régler la tension, sauf DVS_START1 écrire -1 - 10:commandé par DVS_START2:registre d'écriture ne peut pas régler la tension, sauf DVS_START2 écrire - - 11:commandé par DVS_START3:write registre ne peut pas régler la tension, sauf DVS_START3 écrire - |
| 1:0 | RW | 0x0 | PLDO5_VSEL_CTR_SEL PLDO5_VSEL_CTR_SEL: 00:aucun effet 01:commandé par PWRCRTL1:(le contrôle du signal PWRCRTL1 O_ PLD05_VSEL selection PLDO5_ON_VSEL ou PLDO5_SLP_VSEL , et O_ PLDO5_EN selection PLDO5_EN ou PLDO5_SLP_EN) 10:commandé par PWRCRTL2:(le contrôle de signal PWRCRTL2 O_ PLDO5_VSEL sélectionner PLDO5_ON_VSEL ou PLDO5_SLP_VSEL , et O_ PLDO5_EN sélectionner PLDO5_EN ou PLDO5_SLP_EN) 11: contrôlé par PWRCRTL3:(le contrôle de signal PWRCRTL3 O_ PLDO5_VSEL sélectionner PLDO5_ON_VSEL ou PLDO5_SLP_VSEL , et O_ PLDO5_EN sélectionner PLDO5_EN ou PLDO5_SLP_EN) NOTE:Aussitôt que vous entrez en mode SLEEP, tous les canaux O_XX_VSEL sont coupés à SLP_VSEL , il en va de même pour O_XX_EN |

### 0x70 — DVS_START_CTRL {#0x70--dvs_start_ctrl}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:4 | RW | 0x0 | RESV RESV:Réserve |
| 3 | RW | 0x0 | DVS_READ_DATA DVS_READ_DATA: 0: Lorsque DVS_START n'écrit pas 1, la valeur de registre r ead XX_ON_VSEL est la valeur nouvellement écrite; 1: Lorsque DVS_START n'écrira pas 1, la valeur de registre re ad XX_ON_VSEL est la valeur de code val correspondant à la tension réelle |
| 2 | RW | 0x0 | DVS_START3 DVS_START3: Ce bit écrit 1, puis le régulateur DVS v olétage synchrone est configuré comme la puissance su pply de ce groupe |
| 1 | RW | 0x0 | DVS_START2 DVS_START2: Ce bit écrit 1, puis le régulateur DVS v olétage synchrone est configuré comme la puissance su pply de ce groupe |
| 0 | RW | 0x0 | DVS_START1 DVS_START1: Ce bit écrit 1, puis le régulateur DVS v olétage synchrone est configuré comme la puissance su pply de ce groupe |

### 0x71 — PWRCTRL_GPIO {#0x71--pwrctrl_gpio}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | RESV RESV:Réserve |
| 6 | RW | 0x0 | PWRCTRL3_DATA PWRCTRL3_DATA: si la broche PWRCTRL3 est la fonction GPIO, c'est le bit de données |
| 5 | RW | 0x0 | PWRCTRL2 _DATA PWRCTRL2 _DATA: si la broche PWRCTRL2 est la fonction GPIO, c'est le bit de données |
| 4 | RW | 0x0 | SLP1_DATA SLP1_DATA: si la broche PWRCTRL1 est la fonction GPIO, c'est le bit de données |
| 3 | RW | 0x0 | RESV RESV:Réserve |
| 2 | RW | 0x0 | PWRCTRL3_DR PWRCTRL3_DR: Pin PWRCTRL3 utilisé comme GPIO 0:entrée 1:sortie |
| 1 | RW | 0x0 | PWRCTRL2_DR PWRCTRL2_DR: Pin PWRCTRL2 utilisé comme GPIO 0:entrée 1:sortie |
| 0 | RW | 0x0 | PWRCTRL1_DR PWRCTRL1_DR: Pin PWRCTRL1 utilisé comme GPIO 0:entrée 1:sortie |

### 0x72 — SYS_CFG3 {#0x72--sys_cfg3}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | RST_FUN RST_FUN: 00:redémarrer PMU 01: Réinitialiser tous les registres de réinitialisation de l'alimentation, forçant l'état à passer en mode ACTIVE 1X: Réinitialiser tous les registres de réinitialisation de l'alimentation, forçant l'état à passer en mode ACTIVE, et abaisser simultanément le NIP RESETB pour 5mS avant de libérer |
| 5 | RW | 0x0 | DEV_RST DEV_RST: Write 1 réinitialisera le mode PMIC, le mode de réinitialisation est déterminé par RST_FUN (RST_FUN: deux façons de déclencher le mode de réinitialisation : 1) DEV_RST écrire 1; 2) effet PIN PWRCTRL et SLP_FUN=011; 3)RESETB faible |
| 4:2 | RW | 0x0 | RESV RESV:Réserve |
| 1 | RW | 0x0 | SLAVE_RESTART_FUN SLAVE_RESTART_FUN: 1:Lorsque la puce esclave passe par un processus de scinderdo wn, elle déclenche automatiquement un resta rt (le délai intermédiaire est 500ms) 0:aucun effet |
| 0 | RW | 0x0 | DEV_OFF DEV_OFF: Write 1 va lancer une transition ACTIVE vers OFF ou SLEEP vers OFF de périphérique (événement de commutation). Ce morceau est dégagé en état d'extinction. |

### 0x73 — WDT_REG {#0x73--wdt_reg}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:5 | RW | 0x0 | RESV RESV:Réserve |
| 4 | RW | 0x0 | WDT_ACT WDT_ACT: 0: envoyer uniquement l'interruption;1:redémarrer |
| 3 | RW | 0x0 | WDT_EN WDT_EN: activation du chien de garde 0:désactiver 1;facilable |
| 2:0 | RW | 0x0 | WDT_SET WDT_SET:le temps de jeu de chiens de garde: 000:50ms;001:100ms;010:500ms; 011:resve:100:2S;101:10s;110: 1min;111:10min; Quatre rapports dans le dos(100~111) devraient effacer l'interruption de WDT après le temps fixé, sinon le temps avancera 1S. |

### 0x74 — ON_SOURCE {#0x74--on_source}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | ON_PWRON ON_PWRON: PRESSE PWRON pour activer PMU |
| 6 | RW | 0x0 | ON_VDC ON_VDC: DVC set high pour activer PMU |
| 5 | RW | 0x0 | ON_ABNORMAL ON_ABNORMAL: ABNORMAL pour redémarrer le PMU |
| 4 | RW | 0x0 | RESTART_RESETB RESTART_RESETB: PULL LOW le NIP NRESPWRON pour redémarrer le PMU |
| 3 | RW | 0x0 | RESTART_PWRON_LP RESTART_PWRON_LP: Appuyez longuement sur PWRON pour redémarrer le PMU |
| 2 | RW | 0x0 | RESTART_ PWRCTRL RESTART_ PWRCTRL: PIN PWRCTRL ACTIF pour redémarrer le PMU |
| 1 | RW | 0x0 | RESTART_DEV_RST RESTART_DEV_RST: DEV_RST Set 1 et ST_FUN=00 pour redémarrer le PMU |
| 0 | RW | 0x0 | RESTART_WDT RESTART_WDT: chien de garde débordé pour redémarrer le PMU |

### 0x75 — OFF_SOURCE {#0x75--off_source}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | OFF_ PWRCTRL OFF_ PWRCTRL : PIN PWRCTRL ACTIF d'éteindre PMU |
| 6 | RW | 0x0 | VB_SYS_OV VB_SYS_OV: SYS OV pour désactiver PMU |
| 5 | RW | 0x0 | OFF_TSD OFF_TSD:TSD pour désactiver PMU |
| 4 | RW | 0x0 | OFF_SYNC OFF_SYNC: SYNC bas niveau pour désactiver PMU |
| 3 | RW | 0x0 | OFF_DEV_OFF OFF_DEV_OFF: I2C écrire DEV_OFF pour désactiver PMU |
| 2 | RW | 0x0 | OFF_PWRON_LP OFF_PWRON_LP: appuyez sur PWRON pour désactiver PMU |
| 1 | RW | 0x0 | OFF_ABNORMAL OFF_ABNORMAL: Arrêt ABNORMAL |
| 0 | RW | 0x0 | OFF_VB_LO OFF_VB_LO: SYS Faible (si VB_LO_ACT=0)pour désactiver PMU |

### 0x76 — PWRON_KEY {#0x76--pwron_key}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | PWRON_ON_TIME PWRON_ON_TIME: 0:500mS; 1:20mS |
| 6 | RW | 0x0 | PWRON_LP_ACT PWRON_LP_ACT: PWRON long action de la presse 0: Éteignez (Mais si USB est efficace, alors il sera de nouveau démarrer) 1: Éteignez et redémarrez |
| 5:4 | RW | 0x0 | PWRON_LP_OFF_TIME PWRON_LP_OFF_TIME: PWRON temps de presse long: 00: 6s, 01: 8s, 10: 10s, 11: 12s |
| 3:2 | RW | 0x0 | PWRON_LP_TM_SEL&lt;1:0&gt; PWRON_LP_TM_SEL&lt;1:0&gt;: PWRON longue pression sélection de temps d'interruption: 00: 0.5S 01:1S 10:1.5S 11:2S |
| 1:0 | RW | 0x0 | PWRON_DB_SEL&lt;1:0&gt; PWRON_DB_SEL&lt;1:0&gt;: PWRON interruption sélection de temps de rebond: 00: 32uS 01:10mS 10:20mS 11:40mS |

### 0x77 — INT_STS0 {#0x77--int_sts0}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | VB_LO_INT VB_LO_INT: VCC1 sous l'état d'interruption de l'alarme de tension. |
| 6 | RW | 0x0 | VDC_FALL_INT VDC_FALL_INT: interruption de l'événement de chute de VDC |
| 5 | RW | 0x0 | VDC_RISE_INT VDC_RISE_INT: interruption de l'événement ascendant VDC |
| 4 | RW | 0x0 | HOTDIE_INT HOTDIE_INT: état d'interruption de l'événement à chaud. |
| 3 | RW | 0x0 | PWRON_LP_INT PWRON_LP_INT: PWRON PIN longue presse événement interrompre l'état. |
| 2 | RW | 0x0 | PWRON_INT PWRON_INT: état d'interruption de l'événement PWRON. |
| 1 | RW | 0x0 | PWRON_RISE_INT PWRON_RISE_INT: interruption de l'événement ascendant de PWRON |
| 0 | RW | 0x0 | PWRON_FALL_INT PWRON_FALL_INT: interruption de l'événement de chute de PWRON |

### 0x78 — INT_MSK0 {#0x78--int_msk0}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | VB_LO_IM VB_LO_IM: 0:Ne pas masquer interruption 1: masque VCC1 sous tension alarme événement interruption |
| 6 | RW | 0x0 | VDC_FALL_INT_IM VDC_FALL_INT_IM: 0:Ne pas masquer interruption 1: masque VDC chute événement interruption |
| 5 | RW | 0x0 | VDC_RISE_IM VDC_RISE_IM: 0:Ne pas masquer interruption 1: masque VDC interruption événement montant |
| 4 | RW | 0x0 | HOTDIE_IM HOTDIE_IM: 0:Ne pas masquer interruption 1: masque |
| 3 | RW | 0x0 | PWRON_LP_IM PWRON_LP_IM: 0:Ne pas masquer interruption 1: masque PWRON PIN longue interruption de presse événement |
| 2 | RW | 0x0 | PWRON_IM PWRON_IM: 0:Ne pas masquer interruption 1: masque PWRON événement interrompre |
| 1 | RW | 0x0 | PWRON_RISE_INT_IM PWRON_RISE_INT_IM: 0:Ne pas masquer interruption 1: masque PWRON interrompant l'événement montant |
| 0 | RW | 0x0 | PWRON_FALL_INT_IM PWRON_FALL_INT_IM: 0:Ne pas masquer interruption 1: masque PWRON chute événement interruption |

### 0x79 — INT_STS1 {#0x79--int_sts1}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | WDT_INT WDT_INT: interrompre l'effet chien de montre |
| 6 | RW | 0x0 | PWRCTRL1_GPIO_INT PWRCTRL1_GPIO_INT: Pin PWRCTRL1 utilisé comme interruption d'événement GPIO |
| 5 | RW | 0x0 | PWRCTRL2_GPIO_INT PWRCTRL2_GPIO_INT: Pin PWRCTRL2 utilisé comme interruption d'événement GPIO |
| 4 | RW | 0x0 | PWRCTRL3_GPIO_INT PWRCTRL3_GPIO_INT: Pin PWRCTRL3 utilisé comme interruption d'événement GPIO |
| 3 | RW | 0x0 | CRC_ERROR_INT CRC_ERROR_INT: erreur de correction CRC événement interrompre |
| 2:0 | RW | 0x0 | RESV RESV:Réserve |

### 0x7A — INT_MSAK1 {#0x7a--int_msak1}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | WDT_INT_ IM WDT_INT_ IM: 0:Ne pas masquer interruption 1: masque montre effet chien événement interrompre |
| 6 | RW | 0x0 | PWRCTRL1_GPIO_ IM PWRCTRL1_GPIO_ IM: 0:Ne pas masquer interruption 1: masque PWRCTRL1 pin utilisé comme effet GPIO interrompt |
| 5 | RW | 0x0 | PWRCTRL2_GPIO_ IM PWRCTRL2_GPIO_ IM: 0:Ne pas masquer interruption 1: masque PWRCTRL2 pin utilisé comme effet GPIO interrompt |
| 4 | RW | 0x0 | PWRCTRL3_GPIO_ IM PWRCTRL3_GPIO_ IM: 0:Ne pas masquer interruption 1: masque PWRCTRL3 pin utilisé comme effet GPIO interrompt |
| 3 | RW | 0x0 | CRC_ERROR_ IM CRC_ERROR_ IM: 0:Ne pas masquer interruption 1: masque CRC erreur de relecture événement interrompre |
| 2:0 | RW | 0x0 | RESV RESV:Réserve |

### 0x7B — GPIO_INT_CONFIG {#0x7b--gpio_int_config}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:2 | RW | 0x0 | RESV RESV:Réserve |
| 1 | RW | 0x0 | INT_POL INT_POL: polarité de la broche INT 0: faible actif 1: élevé actif |
| 0 | RW | 0x0 | INT_FC_EN INT_FC_EN: interrompre la fonction de chien de garde active 0:désactiver 1:enable |

### 0x7C — DATA_REG0 {#0x7c--data_reg0}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG0 DATA_REG0:Cadre de données |

### 0x7D — DATA_REG1 {#0x7d--data_reg1}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG1 DATA_REG1:Cadre de données |

### 0x7E — DATA_REG2 {#0x7e--data_reg2}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG2 DATA_REG2:Cadre de données |

### 0x7F — DATA_REG3 {#0x7f--data_reg3}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG3 DATA_REG3:Cadre de données |

### 0x80 — DATA_REG4 {#0x80--data_reg4}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG4 DATA_REG4:Cadre de données |

### 0x81 — DATA_REG5 {#0x81--data_reg5}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG5 DATA_REG5:Cadre de données |

### 0x82 — DATA_REG6 {#0x82--data_reg6}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG6 DATA_REG6:Cadre de données |

### 0x83 — DATA_REG7 {#0x83--data_reg7}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG7 DATA_REG7:Cadre de données |

### 0x84 — DATA_REG8 {#0x84--data_reg8}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG8 DATA_REG8:Cadre de données |

### 0x85 — DATA_REG9 {#0x85--data_reg9}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG9 DATA_REG9:Cadre de données |

### 0x86 — DATA_REG10 {#0x86--data_reg10}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG10 DATA_REG10:Cadre de données |

### 0x87 — DATA_REG11 {#0x87--data_reg11}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG11 DATA_REG11:Cadre de données |

### 0x88 — DATA_REG12 {#0x88--data_reg12}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG12 DATA_REG12:Cadre de données |

### 0x89 — DATA_REG13 {#0x89--data_reg13}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG13 DATA_REG13:Cadre de données |

### 0x8A — DATA_REG14 {#0x8a--data_reg14}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG14 DATA_REG14:Cadre de données |

### 0x8B — DATA_REG15 {#0x8b--data_reg15}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:0 | RW | 0x0 | DATA_REG15 DATA_REG15:Cadre de données |

### 0xB2 — BUCK_SEQ_REG0 {#0xb2--buck_seq_reg0}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 |  |  | RESV RESV:Réserve |
| 5:0 | RW | 0x0 | BUCK1_SEQ&lt;5:0&gt; BUCK1_SEQ&lt;5:0&gt;:BUCK1 désactivent la séquence 1MS pour une étape |

### 0xB3 — BUCK_SEQ_REG1 {#0xb3--buck_seq_reg1}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 |  |  | RESV RESV:Réserve |
| 5:0 | RW | 0x0 | BUCK2_SEQ&lt;5:0&gt; BUCK2_SEQ&lt;5:0&gt;:BUCK2 désactivent la séquence 1MS pour une étape |

### 0xB4 — BUCK_SEQ_REG2 {#0xb4--buck_seq_reg2}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 |  |  | RESV RESV:Réserve |
| 5:0 | RW | 0x0 | BUCK3_SEQ&lt;5:0&gt; BUCK3_SEQ&lt;5:0&gt;:BUCK3 désactivent la séquence 1MS pour une étape |

### 0xB5 — BUCK_SEQ_REG3 {#0xb5--buck_seq_reg3}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO6_SEQ&lt;5:4&gt; PLDO6_SEQ&lt;5:4&gt;:PLDO6 désactivent la séquence 1MS pour une étape |
| 5:0 | RW | 0x0 | BUCK4_SEQ&lt;5:0&gt; BUCK4_SEQ&lt;5:0&gt;:BUCK4 désactivent la séquence 1MS pour une étape |

### 0xB6 — BUCK_SEQ_REG4 {#0xb6--buck_seq_reg4}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO6_SEQ&lt;3:2&gt; PLDO6_SEQ&lt;3:2&gt;:PLDO6 désactive la séquence 1MS pour une étape |
| 5:0 | RW | 0x0 | BUCK5_SEQ&lt;5:0&gt; BUCK5_SEQ&lt;5:0&gt;:BUCK5 désactivent la séquence 1MS pour une étape |

### 0xB7 — BUCK_SEQ_REG5 {#0xb7--buck_seq_reg5}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO6_SEQ&lt;1:0&gt; PLDO6_SEQ&lt;1:0&gt;:PLDO6 désactivent la séquence 1MS pour une étape |
| 5:0 | RW | 0x0 | BUCK6_SEQ&lt;5:0&gt; BUCK6_SEQ&lt;5:0&gt;:BUCK6 désactivent la séquence 1MS pour une étape |

### 0xB8 — BUCK_SEQ_REG6 {#0xb8--buck_seq_reg6}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO1_SEQ&lt;5:4&gt; PLDO1_SEQ&lt;5:4&gt;:PLDO1 désactivent la séquence 1MS pour une étape |
| 5:0 | RW | 0x0 | BUCK7_SEQ&lt;5:0&gt; BUCK7_SEQ&lt;5:0&gt;:BUCK7 désactivent la séquence 1MS pour une étape |

### 0xB9 — BUCK_SEQ_REG7 {#0xb9--buck_seq_reg7}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO1_SEQ&lt;3:2&gt; PLDO1_SEQ&lt;3:2&gt;:PLDO1 désactive la séquence 1MS pour une étape |
| 5:0 | RW | 0x0 | BUCK8_SEQ&lt;5:0&gt; BUCK8_SEQ&lt;5:0&gt;:BUCK8 désactivent la séquence 1MS pour une étape |

### 0xBA — BUCK_SEQ_REG8 {#0xba--buck_seq_reg8}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO1_SEQ&lt;1:0&gt; PLDO1_SEQ&lt;1:0&gt;:PLDO1 désactivent la séquence 1MS pour une étape |
| 5:0 | RW | 0x0 | BUCK9_SEQ&lt;5:0&gt; BUCK9_SEQ&lt;5:0&gt;:BUCK9 désactivent la séquence 1MS pour une étape |

### 0xBB — BUCK_SEQ_REG9 {#0xbb--buck_seq_reg9}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO2_SEQ&lt;5:4&gt; PLDO2_SEQ&lt;5:4&gt;:PLDO2 désactivent la séquence 1MS pour une étape |
| 5:0 | RW | 0x0 | BUCK10_SEQ&lt;5:0&gt; BUCK10_SEQ&lt;5:0&gt;:BUCK10 désactivent la séquence 1MS pour une étape |

### 0xBC — BUCK_SEQ_REG10 {#0xbc--buck_seq_reg10}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO2_SEQ&lt;3:2&gt; PLDO2_SEQ&lt;3:2&gt;:PLDO2 désactive la séquence 1MS pour une étape |
| 5:0 | RW | 0x0 | NLDO1_SEQ&lt;5:0&gt; NLDO1_SEQ&lt;5:0&gt;:NLDO1 désactivent la séquence 1MS pour une étape |

### 0xBD — BUCK_SEQ_REG11 {#0xbd--buck_seq_reg11}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO2_SEQ&lt;1:0&gt; PLDO2_SEQ&lt;1:0&gt;:PLDO2 désactivent la séquence 1MS pour une étape |
| 5:0 | RW | 0x0 | NLDO2_SEQ&lt;5:0&gt; NLDO2_SEQ&lt;5:0&gt;:NLDO2 désactivent la séquence 1MS pour une étape |

### 0xBE — BUCK_SEQ_REG12 {#0xbe--buck_seq_reg12}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO3_SEQ&lt;5:4&gt; PLDO3_SEQ&lt;5:4&gt;:PLDO3 désactivent la séquence 1MS pour une étape |
| 5:0 | RW | 0x0 | NLDO3_SEQ&lt;5:0&gt; NLDO3_SEQ&lt;5:0&gt;:NLDO3 désactivent la séquence 1MS pour une étape |

### 0xBF — BUCK_SEQ_REG13 {#0xbf--buck_seq_reg13}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO3_SEQ&lt;3:2&gt; PLDO3_SEQ&lt;3:2&gt;:PLDO3 désactive la séquence 1MS pour une étape |
| 5:0 | RW | 0x0 | NLDO4_SEQ&lt;5:0&gt; NLDO4_SEQ&lt;5:0&gt;:NLDO4 désactivent la séquence 1MS pour une étape |

### 0xC0 — BUCK_SEQ_REG14 {#0xc0--buck_seq_reg14}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | PLDO3_SEQ&lt;1:0&gt; PLDO3_SEQ&lt;1:0&gt;:PLDO3 désactivent la séquence 1MS pour une étape |
| 5:0 | RW | 0x0 | NLDO5_SEQ&lt;5:0&gt; NLDO5_SEQ&lt;5:0&gt;:NLDO5 désactivent la séquence 1MS pour une étape |

### 0xC1 — BUCK_SEQ_REG15 {#0xc1--buck_seq_reg15}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | RESV RESV:Réserve |
| 5:0 | RW | 0x0 | PLDO4_SEQ&lt;5:0&gt; PLDO4_SEQ&lt;5:0&gt;:PLDO4 désactivent la séquence 1MS pour une étape |

### 0xC2 — BUCK_SEQ_REG16 {#0xc2--buck_seq_reg16}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | RESV RESV:Réserve |
| 5:0 | RW | 0x0 | PLDO5_SEQ&lt;5:0&gt; PLDO5_SEQ&lt;5:0&gt;:PLDO5 désactivent la séquence 1MS pour une étape |

### 0xC3 — BUCK_SEQ_REG17 {#0xc3--buck_seq_reg17}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | RESV RESV:Réserve |
| 5:0 | RW | 0x0 | SESET&lt;5:0&gt; SESET&lt;5:0&gt;:PLDO4 désactive la séquence 1MS pour une étape |

### 0xDC — BACKUP_REG7 {#0xdc--backup_reg7}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | BUCK10_SET_SST BUCK10_SET_SST:BUCK10 temps de démarrage en douceur 00:400uS 01:200uS 10:100uS 11:50uS |
| 5:4 | RW | 0x0 | BUCK9_SET_SST BUCK9_SET_SST:BUCK9 temps de démarrage en douceur 00:400uS 01:200uS 10:100uS 11:50uS |
| 3:2 | RW | 0x0 | BUCK8_SET_SST BUCK8_SET_SST:BUCK8 temps de démarrage en douceur 00:400uS 01:200uS 10:100uS 11:50uS |
| 1:0 | RW | 0x0 | BUCK7_SET_SST BUCK7_SET_SST:BUCK7 temps de démarrage en douceur 00:400uS 01:200uS 10:100uS 11:50uS |

### 0xE6 — BACKUP_REG6 {#0xe6--backup_reg6}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | BUCK4_SET_SST BUCK4_SET_SST:BUCK4 temps de démarrage en douceur 00:400uS 01:200uS 10:100uS 11:50uS |
| 5:4 | RW | 0x0 | BUCK3_SET_SST BUCK3_SET_SST:BUCK3 temps de démarrage en douceur 00:400uS 01:200uS 10:100uS 11:50uS |
| 3:2 | RW | 0x0 | BUCK2_SET_SST BUCK2_SET_SST:BUCK2 temps de démarrage en douceur 00:400uS 01:200uS 10:100uS 11:50uS |
| 1:0 | RW | 0x0 | BUCK1_SET_SST BUCK1_SET_SST:BUCK1 temps de démarrage en douceur 00:400uS 01:200uS 10:100uS 11:50uS |

### 0xE7 — BACKUP_REG5 {#0xe7--backup_reg5}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | BUCK5_SET_SST BUCK5_SET_SST:BUCK4 temps de démarrage en douceur 00:400uS 01:200uS 10:100uS 11:50uS |
| 5:4 | RW | 0x0 | RESV RESV:Réserve |
| 3:2 | RW | 0x0 | VCC14_UVSEL VCC14_UVSEL:VCC14 seuil d'entrée sélectionner 0:0.6v 1:0,8v 10:1.0v 11:1.2V |
| 1:0 | RW | 0x0 | VCC13_UVSEL VCC13_UVSEL:VCC13 seuil d'entrée sélectionner 0:0.6v 1:0,8v 10:1.0v 11:1.2V |

### 0xE8 — BACKUP_REG1 {#0xe8--backup_reg1}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK6_SET_SST BUCK6_SET_SST:BUCK4 temps de démarrage en douceur 00:400uS 01:200uS 10:100uS 11:50uS |
| 6:5 | RW | 0x0 | RESV RESV:Réserve |
| 4 | RW | 0x0 | VBOVLOCK_DIS VBOVLOCK_DIS: Après l'activation du PMIC, VBOV verrouillé 0:enable 1:désactivable |
| 3 | RW | 0x0 | SYSOV_SEL SYSOV_SEL: seuil VCCx OVP 0:5.8V 1:5.6V |
| 2 | RW | 0x0 | SPI_4WIRE SPI_4WIRE: Mode SPI sélectionner 0:3wire; 1:4wire |
| 1:0 |  |  | RESV RESV:Réserve |

### 0xE9 — BACKUP_REG2 {#0xe9--backup_reg2}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK_DVS_FPWM_EN BUCK_DVS_FPWM_EN: quand BUCK DVS , puis allumer la fonction FPWM 1:enable 0:disable |
| 6 | RW | 0x0 | LDO_DVS_RLOAD_EN LDO_DVS_RLOAD_EN: lorsque LDO DVS , puis allumer la résistance de décharge interne 1:enable 0:disable |
| 5 | RW | 0x0 | MISO_PAD_OE MISO_PAD_OE: Définir MISO pour la broche de sortie 1:enable 0:disable |
| 4 | RW | 0x0 | WDT_CLR_mask: DOIT les écrire en "1" si vous voulez changer le bit correspondant de WDT_CLR, les bits WDT_CLR _MASK doivent être clairs lorsque WDT_CLR bits ont été écrits. |
| 3:1 | RW | 0x0 | RESV RESV:Réserve |
| 0 | RW | 0x0 | WDT_CLR: Déclencheur WDT retardé 1:enable 0:disable Note: Le temps de retard dépend du temps défini par le chien de garde. Tant que le Bit est écrit comme 1 dans le temps défini, le déclencheur de watchdog sera retardé à nouveau |

### 0xEA — BACKUP_REG3 {#0xea--backup_reg3}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | RESV RESV:Réserve |
| 5:3 | RW | 0x0 | LDO_RATE&lt;2:0&gt; LDO_RATE&lt;2:0&gt;:Taux de variation de la tension après DVS(2M clack) 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; Note: Le taux de variation de tension 0XX désactivé Lorsque change la tension de LDO. |
| 1 | RW | 0x0 | BUCK10_RATE&lt;2&gt; BUCK10_RATE&lt;2&gt;:Taux de variation de tension après DVS(2M clack), 3BIT, BIT&lt;1:0&gt; au 19 Registre 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 0 | RW | 0x0 | BUCK9_RATE&lt;2&gt; BUCK9_RATE&lt;2&gt;: Taux de variation de tension après DVS(2M clack), 3BIT, BIT&lt;1:0&gt; au 18 Registre 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |

### 0xEB — BACKUP_REG4 {#0xeb--backup_reg4}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7 | RW | 0x0 | BUCK8_RATE&lt;2&gt; BUCK8_RATE&lt;2&gt;:Taux de variation de la tension après DVS(2M clack), 3BIT, BIT&lt;1:0&gt; au 17 Registre 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 6 | RW | 0x0 | BUCK7_RATE&lt;2&gt; BUCK7_RATE&lt;2&gt;:Taux de variation de tension après DVS(2M clack), 3BIT, BIT&lt;1:0&gt; au 16 Registre 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 5 | RW | 0x0 | BUCK6_RATE&lt;2&gt; BUCK6_RATE&lt;2&gt;:Taux de variation de la tension après DVS(2M clack), 3BIT, BIT&lt;1:0&gt; au 15 Registre 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 4 | RW | 0x0 | BUCK5_RATE&lt;2&gt; BUCK5_RATE&lt;2&gt;:Taux de variation de tension après DVS(2M clack), 3BIT, BIT&lt;1:0&gt; au 14 Registre 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 3 | RW | 0x0 | BUCK4_RATE&lt;2&gt; BUCK4_RATE&lt;2&gt;:Taux de variation de tension après DVS(2M clack), 3BIT, BIT&lt;1:0&gt; au 13 Registre 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 2 | RW | 0x0 | BUCK3_RATE&lt;2&gt; BUCK3_RATE&lt;2&gt;:Taux de variation de la tension après DVS(2M clack), 3BIT, BIT&lt;1:0&gt; au 12 Registre 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 1 | RW | 0x0 | BUCK2_RATE&lt;2&gt; BUCK2_RATE&lt;2&gt;:Taux de variation de tension après DVS(2M clack), 3BIT, BIT&lt;1:0&gt; au 11 Registre 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |
| 0 | RW | 0x0 | BUCK1_RATE&lt;2&gt; BUCK1_RATE&lt;2&gt;:Taux de variation de tension après DVS(2M clack), 3BIT, BIT&lt;1:0&gt; au 10 Registre 000: 4lsb/1clk;001: 2lsb/1clk;010:1lsb/1clk; 011:1lsb/2clk;100:1lsb/4clk;101: 1lsb/8clk; 110:1lsb/13clk;111:1lsb/32clk; |

### 0xFD — BUCK_RSERVE_REG3 {#0xfd--buck_rserve_reg3}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:6 | RW | 0x0 | RESV RESV:Réserve |
| 5 | RW | 0x0 | BUCK6_EX_RES_SET BUCK6_EX_RES_SET:BUCK6 résistance de rétroaction externe active. 0: Désactiver 1:Activer |
| 4 | RW | 0x0 | BUCK5_EX_RES_SET BUCK5_EX_RES_SET:BUCK5 résistance de rétroaction externe active. 0: Désactiver 1:Activer |
| 3:2 | RW | 0x0 | RESV RESV:Réserve |
| 1 | RW | 0x0 | BUCK2_EX_RES_SET BUCK2_EX_RES_SET:BUCK2 résistance de rétroaction externe active. 0: Désactiver 1:Activer |
| 0 | RW | 0x0 | BUCK1_EX_RES_SET BUCK1_EX_RES_SET:BUCK1 résistance de rétroaction externe active. 0: Désactiver 1:Activer |

### 0xFE — BUCK_RSERVE_REG4 {#0xfe--buck_rserve_reg4}

| Peu | Attribut | Réinitialiser | Descriptif |
| --- | --- | --- | --- |
| 7:1 | RW | 0x0 | RESV RESV:Réserve |
| 0 | RW | 0x0 | BUCK9_EX_RES_SET BUCK9_EX_RES_SET:BUCK9 résistance de rétroaction externe active. 0: Désactiver 1:Activer |

## 6. Gestion thermique {#6-thermal-management}

### 6.1 Aperçu {#61-overview}

Pour la fiabilité et le fonctionnement, la température maximale absolue de jonction de RK806 doit rester inférieure à 125°C. La conception mécanique/thermale d'un smartphone, d'une tablette, d'un appareil de navigation personnel ou d'un produit similaire, son logiciel de gestion thermique et les applications thermiques les plus mauvaises peuvent exposer la jonction à des températures plus élevées. Effectuer des simulations thermiques au niveau du dispositif en utilisant la puissance mesurée pour le cas d'utilisation le plus défavorable.

### 6.2 Caractéristiques thermiques du colis {#62-package-thermal-characteristics}

| QFN7×7-68 | Puissance/W | αJA / °C/W | φJB / °C/W | φJC / °C/W |
| --- | --- | --- | --- | --- |
| RK806 | 2 | 21.99 | 12 | 6.58 |

Essai PCB:4 couches,114×76mm,1.6mm épaisseur,85°C ambiante. Le tableau sans Pb ci-dessous a visiblement corrompu les en-têtes de volume dans l'original (mmcess-C / mmcess-Class / mmcess-Cl); leurs gammes ne peuvent pas être confirmées à partir de ce PDF. Aucune gamme n'a été inventée.

Tableau 6-2. Températures de classification eutectique des procédés SnPb (TC)

| Épaisseur du colis | Volume &lt;350 mms | Volume ≥ 350 mms |
| --- | --- | --- |
| &lt;2.5 mm | 235°C | 220°C |
| ≥2.5 mm | 220°C | 220°C |

Tableau 6-3. Températures de classification des procédés sans Pb (TC)

| Épaisseur du colis | Volume mmcest-C | Classe de volume mmcès | Volume mmcesse-Cl |
| --- | --- | --- | --- |
| &lt;1.6 mm | 260°C | 260°C | 260°C |
| 1.6 mm–2.5 mm | 260°C | 250°C | 245°C |
| &gt;2.5 mm | 250°C | 245°C | 245°C |

1. Le fabricant de l'appareil, mais non l'assembleur/utilisateur de la carte, peut permettre à la température maximale du colis TP de dépasser les valeurs indiquées dans les références sources des tableaux 6-2 et 6-3. Un Tp plus élevé ne change pas la température de classification Tc.
2. Le volume de colis exclut les terminaux externes tels que les boules, les bosses, les terrains et les conduites, et les puits de chaleur non intégrés.
3. La température maximale des composants pendant le réécoulement dépend de l'épaisseur et du volume du colis. Le réécoulement de la convection réduit les gradients de température entre les paquets, mais les gradients causés par différentes masses thermiques SMD peuvent rester.
4. Les niveaux d'humidité-sensibilité pour les composants destinés à un montage sans Pb doivent être évalués en utilisant les températures et profils de classification sans Pb référencés par les tableaux . Ces références de sources sont incohérentes et nécessitent une vérification.
5. Les emballages SMD classés selon un niveau de sensibilité à l'humidité donné selon les procédures/critères J-STD-020, JESD22-A112 (rescindés) ou IPC-SM-786 (rescindés) précédents ne doivent pas être reclassifiés à moins qu'un niveau de classification modifié ou une température de classement supérieure ne soit souhaité.

Tableau 6-4. Profils de refluage de classement

| Caractéristique du profil | Montage eutectique Sn-Pb | Montage sans Pb |
| --- | --- | --- |
| Préchauffe/soupir minimum Tsmin | 100°C | 150°C |
| Préchauffage/soupir maximum Tsmax | 150°C | 200°C |
| Temps Tsmin à Tsmax, ts | 60–120 s | 60–120 s |
| Moyenne de la montée en charge Tsmax à Tp | ≤3°C/s | ≤3°C/s |
| Température du liquide TL | 183°C | 217°C |
| Temps à liquide tL | 60–150 s | 60–150 s |
| Température maximale du colis Tp* | Tableau 6-2 | Tableau 6-3 |
| Temps tp** dans la zone 5°C de la température de classification spécifiée Tc | 20** s | 30** s |
| Moyenne de la réduction de la rampe Tp à Tsmax | ≤6°C/s | ≤6°C/s |
| Temps entre 25°C et le pic | ≤6 min | ≤8 min |

* La tolérance pour la température de profil Tp est un minimum fournisseur et un maximum utilisateur.

** La tolérance pour le temps à la température de profil Tp est un minimum du fournisseur et un maximum de l'utilisateur.

1. Les températures se réfèrent au centre du colis sur la surface du corps orientée vers le haut pendant le reflow (boug en vie; la source le mal orthographie -boug en mouvement). Si les pièces sont redessinées dans une autre orientation, comme le tube mort, Tp doit être à ±2°C de Tp en forme de tube vivant et respecter Tc; sinon, ajuster le profil. Pour une mesure précise de la température corporelle maximale, consultez les recommandations du thermocouple JEP140.
2. Ces profils sont pour la classification/préconditionnement, et non pour le montage de cartes. Élaborer des profils d'assemblage pour le processus réel et la conception de la carte sans dépasser les paramètres mentionnés par la source comme tableau 6-4. Par exemple, avec Tc=260°C et Tp time=30 secondes : le fournisseur doit atteindre au moins 260°C et passer au moins 30 secondes au-dessus de 255°C ; l'utilisateur ne doit pas dépasser 260°C ou 30 secondes au-dessus de 255°C.
3. Chaque composant de la charge d'essai doit satisfaire aux exigences relatives au profil de classification.
4. Les emballages SMD déjà classés selon un niveau de sensibilité à l'humidité selon les procédures/critères J-STD-020, JESD22-A112 (rescindés) ou IPC-SM-786 (rescindés) précédents ne doivent pas être reclassifiés à moins qu'un changement de niveau de classification ou une température de classement supérieure ne soit souhaité.

{% endraw %}
