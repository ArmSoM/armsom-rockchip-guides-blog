---
title: 'Conformité USB 2.0 Rockchip : tests fonctionnels, électriques et d''interopérabilité'
description: 'Conformité USB 2.0 Rockchip: Essais fonctionnels, électriques et d''interopérabilité — V1.0.0'
excerpt: 'Conformité USB 2.0 Rockchip : tests fonctionnels, électriques et d''interopérabilité'
translation_key: 161-rockchip-usb2-compliance-test
slug: 161-rockchip-usb2-compliance-test
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: peripherals
products: []
tags:
- ArmSoM
- Rockchip
- USB
- Conformité
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Conformité USB 2.0 Rockchip : tests fonctionnels, électriques et d'interopérabilité

Référence de la plateforme ArmSoM basée sur la source chinoise RK-CS-YF-129 V1.0.0 (2020 contexte technique). La source couvre toutes les puces Rockchip (29/30/31/32/33/PX/RV familles et MCU) et les noyaux, mais les exigences particulières de ArmSoM, de la topologie USB, BSP et du laboratoire doivent être vérifiées séparément. Aucun essai matériel ou certification n'a été effectué. Aucun PDF en anglais ou chiffres techniques indépendants n'ont été fournis; le tableau de l'étendue des pages est modifiable. Les procédures de certification, les exigences en matière d'outils et les listes de fournisseurs ci-dessous sont des énoncés de sources historiques, et les politiques actuelles ne sont pas vérifiées.

Ambiguïtés de source : La FS hôte est jumelée avec la LS Low-speed et la LS Host Full-speed ; les noms et les exigences sont contradictoires. Les deux entrées interpaquet-gap de périphérique disent EL_22. Préservé tel quel; vérifier par rapport aux spécifications applicables avant l'essai.

[ArmSoM Docs](https://docs.armsom.org/)

## 1. Essais fonctionnels USB 2.0 {#1-usb-20-functional-testing}

Les tests fonctionnels vérifient si le produit met en œuvre les fonctions requises. USB-IF fournit USB20CV (USB 2.0 Command Verifier) pour évaluer les dispositifs à haute, pleine et basse vitesse en fonction du cadre de l'appareil (chapitre 9), de la classe de l'appareil central (chapitre 11), de la classe HID et des spécifications OTG. Il couvre également les spécifications de stockage en masse et de test vidéo. La source nécessite tous les périphériques et moyeux USB pour passer des tests de cadre de l'appareil pour la certification.

USB20CV prend en charge Windows uniquement. La source nécessite Windows 7 ou une version ultérieure et un hôte supportant EHCI. Téléchargements :

- [USB20CV Windows 32 bits](https://usb.org/document-library/usb20cv-x32-bit)
- [USB20CV Windows 64 bits](https://usb.org/document-library/usb20cv-x64-bit)

## 2. Essais électriques USB 2.0 {#2-usb-20-electrical-testing}

Les essais électriques contrôlent principalement les signaux. Les spécifications d'essai électrique USB 2.0 définissent les critères d'essai du produit [2][3]; la source exige que tous les produits USB passent des essais électriques pour la certification USB-IF. Les signaux à grande, pleine et basse vitesse doivent être couverts.

- Basse/pleine vitesse: USB-IF Plein et Basse Vitesse Électrique et Interopérabilité Procédure d'essai de conformité.
- Haute vitesse: Spécifications d'essai de conformité électrique USB 2.0.

La source énumère Keysight, Rohde & Schwarz, Tektronix et Teledyne LeCroy comme des fournisseurs d'oscilloscope reconnus USB-IF. Il recommande les essais du tableau 1 conformément aux spécifications.

Tableau 1: Essais électriques USB 2.0 principaux.

| Élément d ' essai | Besoins |
| --- | --- |
| Essai de qualité du signal du dispositif HS | Référence[2] EL_2 EL_4 EL_5 Données Eye and Masque Test EL_6 Device Rise Time EL_6 Device Fall Time EL_7 Device Non-Monotonic Edge Test |
| Paramètres du paquet HS de l'appareil | Référence[2] EL_21 Sync Field Longueur Test EL_25 EOP Longueur Test EL_22 Mesurer l'intervalle entre les paquets de deuxième et de troisième EL_22 Mesurer l'intervalle entre les paquets de premier et de deuxième |
| Dispositif HS Appareil CHIRP Calendrier | Référence[2] Appareil de mesure EL_28 CHIRP-K Latence EL_29 Appareil de mesure CHIRP-K Durée EL_31 Terminaisons Hi-Speed Activer et D+ Déconnecter le temps |
| Dispositif HS Suspendre/Reprendre/Remettre en ordre | Référence[2] EL_38 EL_39 Suspendre la réponse à l'heure EL_40 Reprendre la réponse à l'heure EL_27 Device CHIRP Réponse à la réinitialisation de l'appareil Hi-Speed EL_28 de l'appareil CHIRP Réponse à la réinitialisation de l'appareil Suspend |
| Appareil HS Essai J/K, SE0_NAK | Référence[2] Essai EL_8 J Essai EL_8 K Essai EL_9 Essai SE0_NAK |
| Sensibilité du récepteur HS | Référence[2] Essai de sensibilité du récepteur EL_18 - champ SYNC minimum EL_17 Test de sensibilité du récepteur EL_16 Test de sensibilité du récepteur @ Squelch |
| Qualité du signal HS hôte | Référence[2] EL_6 Heure de montée EL_6 Heure d'automne EL_3 Données Eye and Masque Test EL_7 Non-Monotonic Edge Test |
| Paramètres du paquet HS hôte | Référence[2] EL_21 Sync Longueur du champ Essai EL_25 EOP Longueur Essai EL_23 Inter-paquet Gap entre les premiers 2 paquets Essai EL_22 Inter-paquet Gap entre le 2e et le 3e paquet Essai EL_55 SOF EOP Largeur Test |
| Déconnecter le HS d'hôte | Référence[2] Essai de détection de déconnexion EL_37 au seuil 525mV Essai de détection de déconnexion EL_36 au seuil 625mV |
| HS CHIRP Horaire | Référence[2] EL_33 CHIRP Réponse au moment EL_34 CHIRP K Largeur EL_34 CHIRP J Largeur EL_35 SOF Réponse au moment du moment |
| HS hôte Suspendre/Resume Calendrier | Référence[2] EL_39 Suspendre la réponse à la minuterie EL_41 Reprendre la réponse à la minuterie |
| Essai HS de l'hôte J/K, SE0_NAK | Référence[2] Essai EL_8 J Essai EL_8 K Essai EL_9 Essai SE0_NAK |
| Essai actuel d'inrush LS/FS de l'hôte | Référence[3] B.4 Essais d'écrasement en cours |
| Test de qualité des signaux FS de l'hôte | Référence[3] B.3.3.1 Essai de qualité des signaux en aval à basse vitesse |
| Test de qualité du signal LS de l'hôte | Référence[3] B.3.3.2 Essai de qualité du signal en aval à pleine vitesse |

Le tableau 1 présente principalement des tests de qualité du signal à grande vitesse. La source fournit le HSETT (High-Speed Electrical Test Tool) basé sur Windows et les liens de téléchargement suivants; son manuel est la version 0.41 de HSET Documentation pour EHCI et xHCI.

- [EHSTETT 32 bits](https://usb.org/document-library/usbhset-ehci-32-bit)
- [EHSTETT 64 bits](https://usb.org/document-library/usbhset-ehci-64-bit)
- [XHSTET 32 bits](https://usb.org/document-library/xhsett-x32)
- [XHSTETT 64 bits](https://usb.org/document-library/xhsett-x64)
- [HSTE Documentation version 0.41 pour EHCI et xHCI](https://usb.org/document-library/hset-documentation-version-041-ehci-and-xhci)

Pour les essais de qualité des signaux du système HS de l'appareil/Host, le dispositif soumis à l'essai doit entrer en mode Packet d'essai pour générer le signal correct. Les contrôleurs de puces utilisent des commandes de test ou HSETT, sous réserve de ces restrictions :

- Appareil USB 2.0 : soit les commandes de test, soit l'outil peut entrer en mode Packet de test.
- USB 2.0 Hôte : seules les commandes de test peuvent entrer en mode Packet Test.

Pour les commandes, voir -USB 2.0 commandes de test et outils de test - dans Rockchip_Developer_Guide_USB_SQ_Test_CN.

## 3. Essais d'interopérabilité USB 2.0 {#3-usb-20-interoperability-testing}

Les dispositifs -Gold Tree , peuvent tester l'interaction avec différents hôtes, par exemple un dénombrement réussi sur un hôte EHCI. La source dit qu'USB-IF n'a pas mandaté les tests d'interopérabilité USB 2.0 à ce moment-là, donc il ne le détaille pas. Voir les procédures d'essai d'interopérabilité xHCI pour les périphériques, les hubs et les hôtes version pour les méthodes.

- [Procédures d'essai d'interopérabilité xHCI](https://usb.org/document-library/xhci-interoperability-test-procedures-peripherals-hubs-and-hosts-version)

## 4. Certification USB 2.0 {#4-usb-20-certification}

La certification USB 2.0 signifie passer des tests USB-IF et obtenir la permission d'utiliser le logo USB. La source énumère deux parcours d'essai : des ateliers de conformité sponsorisés par USB-IF ou des laboratoires indépendants reconnus par USB-IF (https://www.usb.org/labs). Il est dit que le passage donne un ID testing (TID), permettant de trouver des informations sur l'appareil sur le site USB-IF et de se qualifier pour l'utilisation du logo.

La source décrit ce processus général :

1. Faites une demande d'adhésion à USB-IF et obtenez un identifiant de fournisseur (VID).
2. Préparer la liste de contrôle pour les tests de conformité USB.
3. Soumettre le produit à un laboratoire indépendant autorisé.
4. Obtenir le rapport de passage et le certificat.
5. Utilisez le logo USB correspondant.

La source identifie Rockchip comme un membre USB-IF avec VID 0x2207, aussi la valeur par défaut SDK. Il dit que ce VID est uniquement pour le développement/débogage et ne peut pas être autorisé par les développeurs pour la certification de produit; les développeurs devraient demander indépendamment l'adhésion pour obtenir un identifiant fournisseur unique. Il s'agit de la procédure source 2020, et non pas de la substitution des conditions actuelles de licence USB-IF.

## 5. Références {#5-references}

1. [Information sur les essais de la norme USB 2.0](https://usb.org/usb2)

2. [Spécifications d'essai de conformité électrique USB 2.0](https://usb.org/document-library/usb-20-electrical-compliance-test-specification-version-107)

3. [Procédure d'essai de conformité à l'électricité et à l'interopérabilité à pleine et à basse vitesse de l'USB-IF](https://usb.org/document-library/usb-if-full-and-low-speed-electrical-and-interoperability-compliance-test)

4. [HSTE Documentation version 0.41 pour EHCI et xHCI](https://usb.org/document-library/hset-documentation-version-041-ehci-and-xhci)

5. `Rockchip_Developer_Guide_USB_SQ_Test_CN`

{% endraw %}
