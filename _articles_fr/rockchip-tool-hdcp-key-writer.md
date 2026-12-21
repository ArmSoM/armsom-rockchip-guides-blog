---
title: 'HDCP Key Writer: paquet de clés autorisées et fourniture de dispositifs de contrôle'
description: HDCP Key Writer programmes autorisé matériel clé préparé au format .skf de Rockchip. Télécharger l'outil ne fournit pas d'identifiants HDCP ou une licence.
excerpt: HDCP Key Writer programmes autorisé matériel clé préparé au format .skf de Rockchip. Télécharger l'outil ne fournit pas d'identifiants HDCP ou une licence.
translation_key: rockchip-tool-hdcp-key-writer
slug: rockchip-tool-hdcp-key-writer
lang: fr
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- Écrivain de clé HDCP
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![Écrivain de clé HDCP](/assets/rockchip-tools/flows/hdcp-key-writer-en.svg)

## HDCP Key Writer V1.0.1: configuration et emballage {#hdcp-key-writer-v101-configuration-and-packaging}

Les dispositions d'outil sous licence clés HDCP à partir d'un fichier `.skf` spécialement emballé. Le manuel V1.0.1 diffère du colis 1.0.5. Cette section conserve chaque réglage, l'exemple HdcpKeyPack et l'illustration KeyConvertor. Les noms de fichiers et les journaux d'exemples sont affichés, pas les clés réelles.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/e1ef88b767b1/p02-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/e1ef88b767b1/p02-f01.webp" alt="HDCP Key Writer fenêtre principale et écrire journal" width="894" height="569" style="width:100%;max-width:894px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 1: Fenêtre principale de l'auteur de clé HDCP et journal d'écriture</strong></figcaption>
</figure>

### 1. Paramètres généraux et HDCP {#1-general-and-hdcp-settings}

| Réglage | Signification |
|---|---|
| Redémarrer après écriture (写后重启 / Reboot) | Indique s'il faut redémarrer après l'écriture |
| Forcer l’écriture (强制写入 / Force write) | Normalement, il vérifie les dispositions préalables et saute les appareils écrits; le manuel exige cette option parce que le retour HDCP a été supprimé. Ceci décrit cette version seulement. |
| Écriture unique (单次写入 / Single write) | Activer : appuyez sur Écrire à chaque fois. Désactivé : l'insertion d'un périphérique commence à écrire automatiquement |
| Verrouiller la configuration (锁定配置 / Lock configuration) | Empêche de permettre des éléments de programmation dans la fenêtre principale |
| Prise en charge d’ADB (支持 ADB / ADB support) | Exécute `adb reboot loader` avant la programmation |
| Mode de compatibilité 1 / 2 | Modes de plate-forme historique; sur échec la source suggère d'essayer l'un d'eux |
| RK3588 | La sélection explicite de RK3588 parce que son contrôleur et son chiffrement de clé diffèrent |
| HDCP / AES | Activer chaque élément HDCP séparément; pour RK3588, le chiffrement AES transport est activé indépendamment par clé |

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/e1ef88b767b1/p02-f02.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/e1ef88b767b1/p02-f02.webp" alt="Paramètres généraux et options d'écriture HDCP" width="894" height="566" style="width:100%;max-width:894px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 2: Paramètres généraux et options d'écriture HDCP</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/e1ef88b767b1/p03-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/e1ef88b767b1/p03-f01.webp" alt="Activer le chiffrement du transfert AES pour une clé HDCP" width="849" height="364" style="width:100%;max-width:849px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 3: Activer le chiffrement du transfert AES pour une clé HDCP</strong></figcaption>
</figure>

### 2. HdcpKeyPack {#2-hdcpkeypack}

Le script d'extraction qui l'accompagne produit une clé HDCP2.3 par fichier. L'exemple source contient dix fichiers de 1000 octets chacun. Placez-les dans `hdcpkeys` et emballez-les dans skf. Les paquets `--pack`, `--in` sélectionne le répertoire d'entrée et `--out` le fichier de sortie. La sortie existante est écrasée; conservez le lot de production d'abord.

```text
HdcpKeyPack.exe --pack --in .\hdcpkeys --out .\hdcp.skf
```

```text
Current dir is D:\rktools\002-windows\003-hdcp\RKDevInfoTool\bin\
output filename is .\hdcp.skf
dest file exist, will be overwrite
file D:\rktools\002-windows\003-hdcp\RKDevInfoTool\bin\.\hdcpkeys\fw_hdcp_receivers_0737C22DEC.bin size is 1000
file D:\rktools\002-windows\003-hdcp\RKDevInfoTool\bin\.\hdcpkeys\fw_hdcp_receivers_32DC5BF80C.bin size is 1000
file D:\rktools\002-windows\003-hdcp\RKDevInfoTool\bin\.\hdcpkeys\fw_hdcp_receivers_4D64BA99B4.bin size is 1000
file D:\rktools\002-windows\003-hdcp\RKDevInfoTool\bin\.\hdcpkeys\fw_hdcp_receivers_55EEC3E501.bin size is 1000
file D:\rktools\002-windows\003-hdcp\RKDevInfoTool\bin\.\hdcpkeys\fw_hdcp_receivers_62CCAA07DB.bin size is 1000
file D:\rktools\002-windows\003-hdcp\RKDevInfoTool\bin\.\hdcpkeys\fw_hdcp_receivers_9D3355F824.bin size is 1000
file D:\rktools\002-windows\003-hdcp\RKDevInfoTool\bin\.\hdcpkeys\fw_hdcp_receivers_AA113C1AFE.bin size is 1000
file D:\rktools\002-windows\003-hdcp\RKDevInfoTool\bin\.\hdcpkeys\fw_hdcp_receivers_B29B45664B.bin size is 1000
file D:\rktools\002-windows\003-hdcp\RKDevInfoTool\bin\.\hdcpkeys\fw_hdcp_receivers_CD23A407F3.bin size is 1000
file D:\rktools\002-windows\003-hdcp\RKDevInfoTool\bin\.\hdcpkeys\fw_hdcp_receivers_F8C83DD213.bin size is 1000
10 file packed to .\hdcp.skf[CRC: 0xC75F3091]
```

### 3. Convertisseur de clés {#3-keyconvertor}

La dernière page source explique les paramètres de sélection et de conversion des fichiers KeyConvertor par une capture d'écran annotée complète, sans options de ligne de commande distinctes. Le chiffre original est le suivant. Sélectionnez la conversion correspondant au format d'entrée autorisé; ne mélangez pas les versions HDCP, les rôles de récepteur/transmetteur ou les options de puce.

La figure KeyConvertor sélectionne un `.bin` original, définit la plage d'extraction et les touches par fichier de sortie, puis clique sur Extraire. Son exemple divise dix clés à trois par fichier en `1-3`, `4-6`, `7-9` et `10-10`, convertissant chaque bin résultant en skf dans le répertoire `separate_key` illustré. Ces chiffres sont des exemples, et non des quotas de production.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/e1ef88b767b1/p05-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/e1ef88b767b1/p05-f01.webp" alt="Résultats d'extraction, de regroupement et de conversion de KeyConvertor" width="894" height="693" style="width:100%;max-width:894px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 4: Résultats de l'extraction, du regroupement et de la conversion des convertisseurs clés</strong></figcaption>
</figure>

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Répertoire des outils GitHub, versions et SHA-256 {#github-tool-directory-versions-and-sha-256}

Ouvrez le répertoire GitHub correspondant, sélectionnez l'hôte/version requis, puis vérifiez le hash du fichier et extraire le répertoire complet. Liens ci-dessous les répertoires de dépôt ouverts.

[Ouvrir le répertoire des outils sur GitHub](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/hdcp-key-writer)

| Plateforme / version | Fichier | SHA-256 |
|---|---|---|
| Fenêtres / 1.0.5 | `Rockchip_HdcpKey_Writer_V1.0.5-clean.zip` | `39291cd73a8b979de8e70c0109cffecd40f72e26788951a72296449de67c6e3b` |

[GitHub · catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json) · [SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## Documents et chiffres de sources {#source-documents-and-figures}

- Rockchip_User_Guide_HDCP_Key_Flash.pdf

## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [RKDevInfoWriteTool: commande du numéro de série et de la fourniture MAC](/fr/articles/rockchip-tool-devinfo-write/)
- [RK3588 HDCP Developer Guide: Keys, Firmware, HDMI/DP Configuration et dépannage](/fr/articles/046-rockchip-rk3588-hdcp/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
