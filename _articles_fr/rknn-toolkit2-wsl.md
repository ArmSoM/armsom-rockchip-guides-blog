---
title: 'RKNN-Toolkit2 en WSL: installation, connexions de carte et dépannage'
description: Configuration complète WSL, connexions Ethernet/USB, adbkit et libGL.so.1 dépannage avec commandes originales.
excerpt: Configuration complète WSL, connexions Ethernet/USB, adbkit et libGL.so.1 dépannage avec commandes originales.
translation_key: rknn-toolkit2-wsl
slug: rknn-toolkit2-wsl
lang: fr
date: '2026-10-28'
author: Rédaction ArmSoM · documentation source Rockchip
category: ai
products: []
reference_products:
- CM7S
- Sige7S
- Sige7
- AIM7
- LM7
- W3
- Sige5
- CM5
- AIM5
- Sige3
- CM3
- AIM3
tags:
- Rockchip
- RKNN
- Boîte à outils2
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Référence de la plateforme ArmSoM pour l'évaluation sur CM7S/Sige7S (RK3588S), Sige7/AIM7/LM7/W3 (RK3588), Sige5/CM5/AIM5 (RK3576) et les plateformes RK3568 pertinentes. Correspondez à l'OS de la carte, au pilote NPU, au SDK, au Runtime et à la Toolkit2. Aucune combinaison BSP/kernel spécifique ou ArmSoM test matériel n'a été vérifié pour cet article. Les mentions de validation dans la source ne se rapportent qu'à son environnement d'origine.

Source: le dépôt local , fichiers chinois et anglais WSL Markdown, sans version indépendante ou chiffres. Chaque original conserve ses propres commandes et les détenteurs de places ; russe et allemand suivent le fichier anglais. Les lignes -.. et ..2... dans le bloc de code final sont des étiquettes d'étape originales, pas des commandes exécutables. Vérifier la disponibilité des commandes adbkit après l'installation et le paquet libgl1-mesa-glx contre votre système.

[ArmSoM Docs](https://docs.armsom.org/) · [Source de puces](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

{% raw %}

# Utilisation de RKNN-ToolKit2 dans WSL

## 1. Installation de WSL sur l'hôte Windows {#1-installing-wsl-on-windows-host}
- Vous pouvez vous référer au lien suivant pour installer WSL : https://learn.microsoft.com/en-us/windows/wsl/install

## 2. Utilisation de RKNN-Toolkit2 dans WSL {#2-using-rknn-toolkit2-in-wsl}
1. Voir le document[=Rockchip_RKNPU_Quick_Start==](https://github.com/airockchip/rknn-toolkit2/blob/master/doc/) pour installer l'environnement RKNN-ToolKit2 dans WSL
2. Voir le document[=Rockchip_RKNPU_User_Guide==](https://github.com/airockchip/rknn-toolkit2/blob/master/doc/) pour la conversion, la quantification et d'autres opérations en WSL.

## 3. Utilisation de RKNN-Toolkit2 pour le débogage de la carte dans WSL {#3-using-rknn-toolkit2-for-board-debugging-in-wsl}

### 3.1. Installation de adb dans WSL Terminal {#31-installing-adb-in-wsl-terminal}
```
sudo apt update
sudo apt install adb
```

### 3.2 Connexion du périphérique dans WSL {#32-connecting-the-device-in-wsl}
Vous pouvez choisir de connecter le périphérique via Ethernet ou USB.

#### 3.2.1 Connexion Ethernet {#321-ethernet-connection}
```
# 1. Connect the device using Ethernet cable.

# 2. In WSL, use adb connect to connect to the device.
adb connect <IP address:port>
```
`IP address` est l'adresse IP du tableau.


#### 3.2.2 Connexion USB {#322-usb-connection}
```
# 1. Connect the device to Windows via USB.

# 2. Use the adbkit tool in Windows to convert USB to TCP.
npm install --save adbkit
adbkit usb-device-to-tcp <device_id> -p <port>

# Note: Configure WSL to access Windows network.

# 3. In WSL, use adb connect to connect to the device.
adb connect <IP address:port>
```
- `device_id` peut être obtenu en exécutant la commande `adb devices` dans Windows (l'outil adb doit être installé dans Windows).
- `IP address` est l'adresse IP de l'hôte Windows.

### 3.3 Utilisation de RKNN-Toolkit2 pour le débogage des cartes {#33-using-rknn-toolkit2-for-board-debugging}
Voir le document [=Rockchip_RKNPU_User_Guide=](https://github.com/airockchip/rknn-toolkit2/blob/master/doc/) pour l'inférence de la carte, l'analyse de précision et d'autres opérations en WSL.



## Remarques {#notes}
1. Il est recommandé d'installer WSL2 avec la version 22.04 d'Ubuntu, qui a été vérifiée pour fonctionner (d'autres versions sont théoriquement réalisables mais non testées).
2. Si vous rencontrez l'erreur "ImportError: libGL.so.1: ne peut pas ouvrir le fichier d'objet partagé: Aucun fichier ou répertoire de ce genre" en utilisant RKNN-ToolKit2 dans WSL, exécutez le code suivant pour le résoudre:
```
1. Install the required library:
sudo apt update
sudo apt install libgl1-mesa-glx

2. Set the environment variable:
echo 'export LD_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu/mesa' >> ~/.bashrc
source ~/.bashrc
```

{% endraw %}
