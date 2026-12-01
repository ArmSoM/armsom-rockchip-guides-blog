---
title: 'Rockchip Linux Wi-Fi et Bluetooth : liste complète des puces et des modules pris en charge'
description: Tableaux de composants entièrement modifiables, définitions d'état d'origine et notes techniques pour la sélection du matériel ArmSoM ; une validation au niveau du conseil d’administration est requise.
translation_key: 029-rockchip-wifi-bt-support
slug: 029-rockchip-wifi-bt-support
lang: fr
date: '2026-10-15'
author: Rédaction ArmSoM · documentation source Rockchip
category: storage
products:
- Sige7
- CM5
tags:
- Rockchip
- AVL
- wifi-bt
- matériel
keywords: 'Rockchip Linux Wi-Fi et Bluetooth : liste complète des puces et modules pris en charge, ArmSoM, BSP'
excerpt: Tableaux de composants entièrement modifiables, définitions d'état d'origine et notes techniques pour la sélection du matériel ArmSoM ; une validation au niveau du conseil d’administration est requise.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# Rockchip Linux Wi-Fi et Bluetooth : liste complète des puces et des modules pris en charge

<style>.article-content{overflow-wrap:anywhere}.article-content img{aspect-ratio:auto;width:auto;max-width:100%;margin:20px 0}.article-content table{font-size:13px}.article-content th,.article-content td{white-space:nowrap}.article-content mark{background:#fff2a8;color:inherit}</style>

Il s'agit d'une référence de sélection de composants au niveau de la plateforme pour les projets ArmSoM, et non d'une liste de pièces interchangeables vérifiées sur chaque tableau ArmSoM. Pour Sige7 (RK3588) et CM5 (RK3576), consultez la colonne SoC exacte, schématique, BOM peuplé, paquet, rails électriques et révision de carte. L'intégrité des signaux au niveau de la carte et la validation de la production demeurent nécessaires. La source ne spécifie pas une version universelle SDK/BSP ou noyau; correspond à votre BSP, firmware de démarrage et pilotes libérés, et obéit aux notes spécifiques à la partie. Aucun essai matériel n'a été effectué pour cet article; les états sources et les exemples ne sont pas des mesures ArmSoM.

La description officielle Sige7 énumère AP6275P. Cela ne valide pas tous les modules de cette liste sur Sige7. Match SDIO/PCIe/USB, BT UART/PCM, firmware, pilote, conception d'antenne et le BSP exact. SS, ST et DS sont différents niveaux de preuve.

Source : `Rockchip_Support_List_Linux_WiFi_BT_Ver2.0_20250619.pdf`, V2.0.

Les fichiers fournis dans les dossiers chinois et anglais sont identiques en octets et principalement en anglais. Les trois éditions utilisent les mêmes figures originales ; il n'y a pas de chiffres distincts en langue chinoise. Le texte de couverture/juridique et l’historique des révisions sont omis. Les notes techniques de bas de page sont conservées.

[ArmSoM Sige7](https://docs.armsom.org/armsom-sige7) · [ArmSoM CM5](https://docs.armsom.org/armsom-cm5) · [Notes de rédaction](/docs/rockchip-avl-wifi-bt/EDITORIAL-NOTES.md)

## 1. Comment lire cette liste {#1-how-to-read-this-list}

Les symboles d'état décrivent la portée de la validation de la source, et non l'approbation automatique de votre tableau. Les cellules vides restent vides ; ne les interprétez pas comme un support. Les numéros de pièces, suffixes, quantités et statuts de plate-forme sont conservés. EOL signifie fin de vie ; AUTO et IT sont conservés comme labels de source, et non comme qualifications nouvellement certifiées.

- Pour les autres modèles AP/Realtek, reportez-vous à la section sur le portage de la documentation de développement Wi-Fi/BT.

- Pour les puces ou modules d'autres fabricants, contactez leur fabricant pour obtenir de l'aide concernant le portage du pilote ; la documentation de développement Wi-Fi/BT décrit également le portage.

- Le guide de développement et la liste de support sont disponibles à partir de https://redmine.rock-chips.com/documents/52 .

- BT signifie Bluetooth ; ac désigne le Wi-Fi 5 et ax désigne le Wi-Fi 6.

- L'état décrit l'état de vérification ou le mode de support sur la plateforme RK : SS = SDK Support ; ST = Échantillon testé ; DS = Prise en charge de la fiche technique. DS ne constitue pas une revendication de validation détaillée de la plate-forme.

- Antenne fait référence aux antennes Wi-Fi. Certains modules utilisent une seule antenne BT séparée : le Wi-Fi peut être 2T2R tandis que le Bluetooth est indépendamment 1T1R. Tenez-en compte lors de la sélection et de la conception du matériel.

## Tableaux de compatibilité complets {#complete-compatibility-tables}

Les tableaux sont séparés par page source pour la traçabilité, non raccourcis. Faites défiler horizontalement pour voir chaque colonne SoC. Les entrées source répétées sont conservées, y compris les doublons conflictuels.

### Source page 1 {#source-page-1}

| Vendeur | Puce/module Wi-Fi | Interface Wi-Fi | Génération Wi-Fi | Norme IEEE 802.11 | Débit de données maximal | MCU basse consommation | Bande 2.4GHz | Bande 5.0GHz | Bande 6.0GHz | Antenne | Norme BT | Interface BT | État | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Rockchip | RK960 | SDIO | Wi-Fi 4 | 802.11b/g/n | 72Mbps |  | √ | × | × | 1T1R | 5.3 | UART/PCM | SS |  |
| Rockchip | RK962 | SDIO | Wi-Fi 4 | 802.11b/g/n | 72Mbps | √ | √ | × | × | 1T1R | 5.3 | UART/PCM | SS |  |
| Rockchip | RK915 | SDIO | Wi-Fi 4 | 802.11b/g/n | 65Mbps |  | √ | × | × | 1T1R | × | × | SS |  |
| Synaptiques (IC) | SYN43756E | SDIO/PCIe | Wi-Fi 6E | 802.11a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | √ | 2T2R | 5.4 | UART/PCM | DS |  |
| Synaptiques (IC) | SYN43711 | SDIO/PCIe | Wi-Fi 6E | 802.11a/b/g/n/ac/ax | 600Mbps |  | √ | √ | √ | 1T1R | 5.4 | UART/PCM | DS |  |
| Synaptiques (IC) | SYN43752 | SDIO/PCIe | Wi-Fi 6 | 802.11a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | × | 2T2R | 5.4 | UART/PCM | DS |  |
| Synaptiques (IC) | SYN43598 | SDIO/PCIe | Wi-Fi 5 | 802.11a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | 5.2 | UART/PCM | DS |  |
| Synaptiques (IC) | SYN43456 | SDIO | Wi-Fi 5 | 802.11a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 5.2 | UART/PCM | DS |  |
| Synaptiques (IC) | SYN43436 | SDIO | Wi-Fi 4 | 802.11b/g/n | 72Mbps |  | √ | × | × | 1T1R | 5.4 | UART/PCM | DS |  |
| Synaptiques (IC) | BCM430132 | SDIO | Wi-Fi 4 | 802.11a/b/g/n | 72Mbps |  | √ | √ | × | 1T1R | 5.4 | UART/PCM | DS |  |
| Realtek (IC) | RTL8852C | PCIe/USB | Wi-Fi 6E | 802.11 a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | √ | 2T2R | 5.3 | UART/USB/PCM | DS |  |
| Realtek (IC) | RTL8852B | SDIO/PCIe/USB | Wi-Fi 6 | 802.11 a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | × | 2T2R | 5.2 | UART/USB/PCM | DS |  |
| Realtek (IC) | RTL8832BU | USB | Wi-Fi 6 | 802.11 a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | × | 2T2R | × | × | DS |  |
| Realtek (IC) | RTL8851B | SDIO/PCIe/USB | Wi-Fi 6 | 802.11 a/b/g/n/ac/ax | 600Mbps |  | √ | √ | × | 1T1R | 5.3 | UART/USB/PCM | DS |  |
| Realtek (IC) | RTL8822C | SDIO/PCIe/USB | Wi-Fi 5 | 802.11a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | 5 | UART/USB/PCM | SS |  |
| Realtek (IC) | RTL8822E | SDIO/USB | Wi-Fi 5 | 802.11a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | 5.3 | UART/PCM | SS |  |
| Realtek (IC) | RTL8821C | SDIO/PCIe/USB | Wi-Fi 5 | 802.11a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 4.2 | UART/USB/PCM | DS |  |
| Realtek (IC) | RTL8812CU | USB | Wi-Fi 5 | 802.11a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | × | × | DS | EFEM |
| Realtek (IC) | RTL8812EU | USB | Wi-Fi 5 | 802.11a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | × | × | DS |  |
| Realtek (IC) | RTL8811CU | USB | Wi-Fi 5 | 802.11a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | × | × | DS |  |
| Realtek (IC) | RTL8192E | SDIO/USB | Wi-Fi 4 | 802.11 b/g/n | 300Mbps |  | √ | × | × | 2T2R | × | × | DS | EFEM |

### Source page 2 {#source-page-2}

| Vendeur | Puce/module Wi-Fi | Interface Wi-Fi | Génération Wi-Fi | Norme IEEE 802.11 | Débit de données maximal | MCU basse consommation | Bande 2.4GHz | Bande 5.0GHz | Bande 6.0GHz | Antenne | Norme BT | Interface BT | État | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Realtek (IC) | RTL8192F | SDIO/USB | Wi-Fi 4 | 802.11 b/g/n | 300Mbps |  | √ | × | × | 2T2R | × | × | DS |  |
| Realtek (IC) | RTL8733B | SDIO/USB | Wi-Fi 4 | 802.11 a/b/g/n | 150Mbps |  | √ | √ | × | 1T1R | 5.2 | UART/PCM | DS |  |
| Realtek (IC) | RTL8723D | SDIO/USB | Wi-Fi 4 | 802.11 b/g/n | 150Mbps |  | √ | × | × | 1T1R | 4.2 | UART/USB/PCM | SS |  |
| Realtek (IC) | RTL8731B | SDIO/USB | Wi-Fi 4 | 802.11 a/b/g/n | 150Mbps |  | √ | √ | × | 1T1R | × | × | DS |  |
| Realtek (IC) | RTL8189FTV | SDIO | Wi-Fi 4 | 802.11 b/g/n | 150Mbps |  | √ | × | × | 1T1R | × | × | SS |  |
| Realtek (IC) | RTL8189ES/EM | SDIO | Wi-Fi 4 | 802.11 b/g/n | 150Mbps |  | √ | × | × | 1T1R | × | × | DS |  |
| Realtek (IC) | RTL8188FTV | USB | Wi-Fi 4 | 802.11 b/g/n | 150Mbps |  | √ | × | × | 1T1R | × | × | SS |  |
| Realtek (IC) | RTL8761BTV | × | × | × | × |  | × | × | × | × | 5.0 | UART | ST |  |
| Realtek (IC) | RTL8188EUS-VH | USB | Wi-Fi 4 | 802.11 b/g/n | 150Mbps |  | √ | × | × | 1T1R | × | × | DS | EFEM |
| Infineon (IC) | CYW55572 | SDIO/PCIe | Wi-Fi 6 | 802.11 a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | √ | 2T2R | 5.4 | UART/PCM | DS |  |
| Infineon (IC) | CYW55513 | SDIO/SPI | Wi-Fi 6E | 802.11 a/b/g/n/ac/ax | 600Mbps |  | √ | √ | √ | 1T1R | 5.4 | UART/PCM | DS |  |
| Infineon (IC) | CYW54591 | SDIO/PCIe | Wi-Fi 5 | 802.11a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | 5.4 | UART/PCM | DS |  |
| Infineon (IC) | CYW43455 | SDIO | Wi-Fi 5 | 802.11a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 5.3 | UART/PCM | ST |  |
| Infineon (IC) | CYW4373 | SDIO/PCIe/USB | Wi-Fi 5 | 802.11a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 5.4 | UART/PCM | DS |  |
| Infineon (IC) | CYW43438 | SDIO | Wi-Fi 4 | 802.11 b/g/n | 72Mbps |  | √ | × | × | 1T1R | 5.2 | UART/PCM | ST |  |
| Infineon (IC) | CYW43012 | SDIO/SPI | Wi-Fi 4 | 802.11a/b/g/n | 72Mbps |  | √ | √ | × | 1T1R | 5.2 | UART/PCM | DS |  |
| Infineon (IC) | CYW43439 | SDIO | Wi-Fi 4 | 802.11 b/g/n | 65Mbps |  | √ | × | × | 1T1R | 5.2 | UART/PCM | DS |  |
| AIC (IC) | AIC8800D80 | SDIO/PCIe/USB | Wi-Fi 6 | 802.11a/b/g/n/ac/ax | 600Mbps |  | √ | √ | × | 1T1R | 5.4 | UART/PCM | DS |  |
| AIC (IC) | AIC8800D | SDIO/USB | Wi-Fi 6 | 802.11b/g/n/ax | 286.80Mbps |  | √ | × | × | 1T1R | 5.2 | UART/PCM | ST |  |
| SeekWave (IC) | EA6621Q | SDIO | Wi-Fi 6 | 802.11a/b/g/n/ac/ax | 600Mbps |  | √ | √ | × | 1T1R | 5.0 | UART/PCM | ST |  |
| Unisoc (IC) | UWE5621DS | SDIO | Wi-Fi 5 | 802.11a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | 5.0 | UART/PCM | DS |  |
| iComm (IC) | SSV6155P | USB | Wi-Fi 4 | 802.11b/g/n | 150Mbps |  | √ | × | × | 1T1R | × | × | DS |  |
| iComm (IC) | SV6158 | SDIO | Wi-Fi 4 | 802.11b/g/n | 150Mbps |  | √ | × | × | 1T1R | × | × | DS |  |
| iComm (IC) | SV6256 | SDIO | Wi-Fi 4 | 802.11a/b/g/n | 150Mbps |  | √ | √ | × | 1T1R | × | × | DS |  |
| AltoBeam (IC) | ATBM603x | SDIO/USB | Wi-Fi 4 | 802.11b/g/n | 150Mbps |  | √ | × | × | 1T1R | × | × | ST |  |
| AltoBeam (IC) | ATBM6441 | SDIO | Wi-Fi 4 | 802.11b/g/n | 72Mbps | √ | √ | × | × | 1T1R | × | × | ST |  |
| AltoBeam (IC) | ATBM6461 | SDIO | Wi-Fi 6 | 803.11b/g/n/ax | 286.8Mbps | √ | √ | × | × | 1T1R | 5.0 | × | ST |  |
| Hisilicium (IC) | Hi3861L | SDIO | Wi-Fi 4 | 802.11b/g/n | 72Mbps | √ | √ | × | × | 1T1R | × | × | SS |  |
| Hisilicium (IC) | Salut3853 | SDIO | Wi-Fi 6 | 802.11b/g/n/ax | 150Mbps | √ | √ | × | × | 1T1R | 5.3 | × | ST |  |
| Ampak (Module) | AP6275 (SYN43752) | SDIO/PCIe | Wi-Fi 6 | 802.11a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | × | 2T2R | 5.3 | UART/PCM | SS |  |
| Ampak (Module) | AP6611 （SYN43711） | SDIO/PCIe | Wi-Fi 6E | 802.11a/b/g/n/ac/ax | 600Mbps |  | √ | √ | √ | 1T1R | 5.3 | UART/PCM | ST |  |
| Ampak (Module) | AP6281 (SYN4381) | SDIO/PCIe | Wi-Fi 6E | 802.11a/b/g/n/ac/ax | 600Mbps |  | √ | √ | √ | 1T1R | 5.3 | UART/PCM | DS |  |
| Ampak (Module) | AP6276 (SYN43756E） | SDIO/PCIe | Wi-Fi 6E | 802.11a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | √ | 2T2R | 5.3 | UART/PCM | ST |  |
| Ampak (Module) | AP6398S (SYN43598) | SDIO | Wi-Fi 5 | 802.11a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | 5.2 | UART/PCM | SS |  |
| Ampak (Module) | AP6256 (SYN43456) | SDIO | Wi-Fi 5 | 802.11a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 5.2 | UART/PCM | SS |  |
| Ampak (Module) | AP6203BM (BCM430132) | SDIO | Wi-Fi 4 | 802.11b/g/n | 72Mbps |  | √ | √ | × | 1T1R | 5.4 | UART/PCM | ST |  |
| Ampak (Module) | AP6212 （BCM43438） | SDIO | Wi-Fi 4 | 802.11b/g/n | 72Mbps |  | √ | × | × | 1T1R | 5.4 | UART/PCM | SS |  |

### Source page 3 {#source-page-3}

| Vendeur | Puce/module Wi-Fi | Interface Wi-Fi | Génération Wi-Fi | Norme IEEE 802.11 | Débit de données maximal | MCU basse consommation | Bande 2.4GHz | Bande 5.0GHz | Bande 6.0GHz | Antenne | Norme BT | Interface BT | État | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ITON (Module) | BW3752-50BX (SYN43752) | SDIO/PCIe | Wi-Fi 6 | 802.11a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | × | 2T2R | 5.2 | UART/PCM | ST |  |
| ITON (Module) | BW756E-50B2 (SYN43756E) | SDIO/PCIe | Wi-Fi 6E | 802.11a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | √ | 2T2R | 5.3 | UART/PCM | ST |  |
| ITON (Module) | BW3598-50BX (SYN43598) | SDIO/PCIe | Wi-Fi 5 | 802.11a/b/g/n/ac | 867Mbps |  | √ | √ | × | 2T2R | 5.2 | UART/PCM | ST |  |
| ITON (Module) | BW3456-44B1 (SYN43456) | SDIO | Wi-Fi 5 | 802.11a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 5.2 | UART/PCM | ST |  |
| ITON (Module) | BW0132-44B1 (BCM430132) | SDIO | Wi-Fi 4 | 802.11a/b/g/n | 72Mbps |  | √ | √ | × | 1T1R | 5.2 | UART/PCM | ST |  |
| ITON (Module) | BW436S-44B1 (SYN43436) | SDIO | Wi-Fi 4 | 802.11b/g/n | 72Mbps |  | √ | × | × | 1T1R | 5.2 | UART/PCM | ST |  |
| AzureWave (Module) | AW-XM606 (CYW55513) | SDIO/SPI | Wi-Fi 6E | 802.11 a/b/g/n/ac/ax | 600Mbps |  | √ | √ | √ | 1T1R | 5.3 | UART/PCM | DS |  |
| AzureWave (Module) | AW-XM650 (CYW55512) | SDIO/SPI | Wi-Fi 6 | 802.11 a/b/g/n/ac/ax | 600Mbps |  | √ | √ | × | 1T1R | 5.3 | UART/PCM | DS |  |
| AzureWave (Module) | AW-XM643 (CYW55573) | SDIO/PCIE | Wi-Fi 6E | 802.11 a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | √ | 2T2R | 5.3 | UART/PCM | DS |  |
| AzureWave (Module) | AW-XM612 (CYW55572) | SDIO/PCIE | Wi-Fi 6 | 802.11 a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | × | 2T2R | 5.3 | UART/PCM | ST |  |
| AzureWave (Module) | AW-XM632 (CYW55571) | SDIO/PCIE | Wi-Fi 6 | 802.11 a/b/g/n/ac/ax | 600Mbps |  | √ | √ | √ | 1T1R | 5.3 | UART/PCM | DS |  |
| AzureWave (Module) | AW-CM467 (CYW4373) | SDIO/USB | Wi-Fi 5 | 802.11a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 5.2 | UART/PCM/U SB | DS |  |
| AzureWave (Module) | AW-CM572 (CYW54591) | SDIO | Wi-Fi 5 | 802.11a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | 5.1 | UART/PCM | DS |  |
| AzureWave (Module) | AW-CM256SM (CYW43455) | SDIO | Wi-Fi 5 | 802.11a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 5.3 | UART/PCM | DS |  |
| AzureWave (Module) | AW-AM497 (CYW43012) | SDIO | Wi-Fi 4 | Compatible 802.11 b/g/n/ac | 78Mbps |  | √ | √ | × | 1T1R | 5.2 | UART/PCM | DS |  |
| AzureWave (Module) | AW-NM372SM (CYW43438) | SDIO | Wi-Fi 4 | 802.11 b/g/n | 72Mbps |  | √ | × | × | 1T1R | 5.1 | UART/PCM | DS |  |
| AzureWave (Module) | AW-NM512 (CYW43439) | SDIO | Wi-Fi 4 | 802.11 b/g/n | 72Mbps |  | √ | × | × | 1T1R | 5.2 | UART/PCM | DS |  |
| Quectel (Module) | FCS866R (RTL8852BS-CG) | SDIO | Wi-Fi 6 | 802.11a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | × | 2T2R | 5.2 | UART/PCM | DS |  |
| Quectel (Module) | FCE863R (RTL8852BE-VR-CG) | PCIe | Wi-Fi 6 | 802.11a/b/g/n/ac/ax | 1200Mbps |  | √ | √ | × | 2T2R | 5.2 | UART/PCM | DS |  |
| Quectel (Module) | FCU760K/FCS960K (AIC8800D80) | USB/SDIO | Wi-Fi 6 | 802.11a/b/g/n/ac/ax | 600Mbps |  | √ | √ | × | 1T1R | 5.4 | UART/PCM | DS |  |
| Quectel (Module) | FCS961K (AIC8800DC) | SDIO | Wi-Fi 6 | 802.11 b/ g/ n/ hache | 286Mbps |  | √ | × | × | 1T1R | 5.2 | UART/PCM | DS |  |
| Quectel (Module) | FC80A (CYW54591) | SDIO | Wi-Fi 5 | 802.11a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | 5.1 | UART/PCM | DS |  |
| Quectel (Module) | FCS850R (RTL8822CS-VS-CG) | SDIO | Wi-Fi 5 | 802.11a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | 5.0 | UART/PCM | DS |  |
| Quectel (Module) | FCS851U (UWE5621) | SDIO | Wi-Fi 5 | 802.11a/b/g/n/ac | 866Mbps |  | √ | √ | × | 2T2R | 5.0 | UART/PCM | DS |  |
| Quectel (Module) | FCS950R (RTL8821CS-CG) | SDIO | Wi-Fi 5 | 802.11a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 4.2 | UART/PCM | DS |  |
| Quectel (Module) | FC905A (CYW43455) | SDIO | Wi-Fi 5 | 802.11a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 5.0 | UART/PCM | DS |  |
| Quectel (Module) | FCS940R (RTL8723DS-CG) | SDIO | Wi-Fi 4 | 802.11 b/g/n | 150Mbps |  | √ | × | × | 1T1R | 5.0 | UART/PCM | DS |  |

### Source page 4 {#source-page-4}

| Vendeur | Puce/module Wi-Fi | Interface Wi-Fi | Génération Wi-Fi | Norme IEEE 802.11 | Débit de données maximal | MCU basse consommation | Bande 2.4GHz | Bande 5.0GHz | Bande 6.0GHz | Antenne | Norme BT | Interface BT | État | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Quectel (Module) | FC908A (CYW43438) | SDIO | Wi-Fi 4 | 802.11 b/g/n | 72Mbps |  | √ | × | × | 1T1R | 5.1 | UART/PCM | ST |  |
| Quectel (Module) | FCS945R (RTL8733BS-CG) | SDIO | Wi-Fi 4 | 802.11a/b/g/n | 150Mbps |  | √ | √ | × | 1T1R | 5.2 | UART/PCM | DS |  |
| Quectel (Module) | FCU741R (RTL8731BU-CG) | USB | Wi-Fi 4 | 802.11a/b/g/n | 150Mbps |  | √ | √ | × | 1T1R | × | × | DS |  |
| Quectel (Module) | FC30R (RTL8189EM-VI-CG) | SDIO | Wi-Fi 4 | 802.11 b/g/n | 150Mbps |  | √ | × | × | 1T1R | × | × | DS |  |
| CVTE (Module) | SKI.WB800DS2.1 (AIC8800D) | SDIO/USB | Wi-Fi 6 | 802.11 a/b/g/n/ac/ax | 286Mbps |  | √ | √ | × | 1T1R | 5.2 | UART/PCM | ST |  |
| CVTE (Module) | SKI.WB800D80S.1 (AIC8800D80) | SDIO/USB | Wi-Fi 6 | 802.11 a/b/g/n/ac/ax | 600Mbps |  | √ | √ | × | 1T1R | 5.3 | UART/PCM | ST |  |
| Murata (Module) | SP-ZZ1ZC-C (CYW88459) | PCIe | Wi-Fi 5 | 802.11a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 5.1 | UART/PCM | ST | Automobile |
| nFore (module) | NF3205PQ | PCIe | Wi-Fi 5 | 802.11a/b/g/n/ac | 433Mbps |  | √ | √ | × | 1T1R | 5.0 | UART/PCM | DS | Automobile |

## Références officielles {#official-references}

[Rockchip Redmine](https://redmine.rock-chips.com/documents/52)

Certaines ressources Redmine nécessitent un compte autorisé. Cette édition est basée sur la version fournie et ne prétend pas qu'il s'agit de la dernière version.

{% endraw %}
