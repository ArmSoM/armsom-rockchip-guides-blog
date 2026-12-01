---
title: 'rk_sign_tool et sign_tool: préparer et vérifier le firmware Rockchip signé'
description: Signer prépare les artefacts de démarrage pour une chaîne de fiducie établie. Il est séparé de la programmation d'un hachage à clé publique en OTP/eFuse.
excerpt: Signer prépare les artefacts de démarrage pour une chaîne de fiducie établie. Il est séparé de la programmation d'un hachage à clé publique en OTP/eFuse.
translation_key: rockchip-tool-rk-sign-tool
slug: rockchip-tool-rk-sign-tool
lang: fr
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- rk_sign_tool et sign_tool
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![rk_sign_tool et sign_tool](/assets/rockchip-tools/flows/rk-sign-tool-en.svg)

## sign_tool V1.0: signature, vérification et signature externe {#sign_tool-v10-signing-verification-and-external-signing}

Cette section convertit le manuel complet de signature de ligne de commande. Les exemples utilisent `sign_tool`; ils n'impliquent pas des options identiques dans chaque version `rk_sign_tool`. La signature est distincte de la programmation OTP/eFuse. Drapeau `0x20` permet explicitement l'écriture de minichargeur OTP et doit être examiné en fonction du design Secure Boot correspondant.

| SoC | Digest | Signature | Paddding |
|---|---|---|---|
| 3229, 3228h, 3368, 3228, 3288, 3399, 3328 | SHA256 | RSA2048 | NOPADD |
| 3588, 3566, 3568, 3308, 3326, px30, 1808, 3228P, 1109, 1126, 2206 | SHA256 | RSA2048 | PSSPADD |

### 1. Préparation {#1-preparation}

Générer une paire de clés RSA2048, explicitement avec `--bits=2048` ou par défaut. Sélectionnez la puce, puis chargez les clés privées/publiques. Ces choix sont sauvegardés et ne doivent pas être répétés si inchangés. `1126` et les noms de fichiers ci-dessous sont des exemples.

```text
sign_tool kk --bits=2048
sign_tool kk
sign_tool cc --chip=1126
sign_tool.exe lk --key private_key.pem --pubkey public_key.pem
```

Les drapeaux de signature optionnels et le répertoire de données intermédiaires suivent. Le répertoire peut également fournir des entrées pour la signature externe. Les deux commandes `kk` sont des alternatives, pas une instruction pour générer les clés deux fois.

```text
sign_tool ss --flag=0x20
sign_tool ss --out .\data_out
```

### 2. Signer et vérifier cinq types d'objets {#2-sign-and-verify-five-object-types}

Une image de mise à jour complète est décompilée, ses composants chargeurs/boot/boot/trust signés et recompaquetés, ce qui prend plus de temps. Pour les schémas A/B, l'outil ne doit pas signer le démarrage : définissez `exclude_boot_sign=true` dans `setting.ini`. La signature du chargeur insère les structures de sécurité lors du déballage/repackage. IDBlock est généré par mkimage et contient des structures de démarrage, initialisation DDR et code de démarrage. Les configurations de test DDR et les images uboot/trust/boot ont des commandes séparées.

```text
sign_tool sf --firmware update.img
sign_tool vf --firmware update.img

sign_tool sl --loader miniloader.bin
sign_tool vl --loader miniloader.bin

sign_tool sb --idb 1126_idblock.bin
sign_tool vb --idb 1126_idblock.bin

sign_tool sd --cfg 1126_ddr_test.cfg
sign_tool vd --cfg 1126_ddr_test.cfg

sign_tool si --img uboot.img
sign_tool vi --img uboot.img
```

### 3.1 Extraire les données à signer {#31-extract-data-to-sign}

L'extraction ne peut utiliser que la clé publique. Définir l'extrait et le répertoire de sortie, puis exécuter toute opération de signature de la section 2; l'exemple extrait de update.img.

```text
sign_tool ss --extract
sign_tool ss --out wait_sign_dir
sign_tool sf --firmware update.img
```

### 3.2 Signer à l ' extérieur {#32-sign-externally}

Signez chaque fichier avec la clé privée et remettez les résultats dans `wait_sign_dir` sous les noms de fichiers originaux. L'exemple PSS est restauré dans une ligne de commande avec des arguments inchangés. Pour NOPADD, créez un tampon de 256 octets rempli de zéro, copiez le digest SHA256 dans ses 32 derniers octets, puis exécutez la deuxième commande. Correspond à l'algorithme de la table des puces.

```text
openssl pkeyutl -sign -in to_sign.bin -inkey privatekey.pem -out signed.bin -pkeyopt digest:sha256 -pkeyopt rsa_padding_mode:pss -pkeyopt rsa_pss_saltlen:-1

openssl rsautl -sign -in to_sign.bin -inkey privatekey.pem -raw -out signed.bin
```

### 3.3 Signatures d'injection {#33-inject-signatures}

```text
sign_tool ss --inject
sign_tool sf --firmware update.img
```

L'outil lit les signatures du répertoire précédemment configuré et les injecte dans les emplacements correspondants. Vérifiez ensuite avec la commande `v*` correspondante. Aucune signature, programmation OTP ou programmation d'appareil n'a été effectué pour cet article.

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Répertoire des outils GitHub, versions et SHA-256 {#github-tool-directory-versions-and-sha-256}

Ouvrez le répertoire GitHub correspondant, sélectionnez l'hôte/version requis, puis vérifiez le hash du fichier et extraire le répertoire complet. Liens ci-dessous les répertoires de dépôt ouverts.

[Ouvrir le répertoire des outils sur GitHub](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/rk-sign-tool)

| Plateforme / version | Fichier | SHA-256 |
|---|---|---|
| Linux / 1.42 | `rk_sign_tool_v1.42_linux.zip` | `799a0fad6e363b141e244580479ed8434e05c070d924db8a289e277e50a7ca1d` |
| Linux / instantané du répertoire | `rk_sign_tool-linux-directory-snapshot.zip` | `db3cd185e5e38b886be0a162a92d3400368acfb5684744b8e91af5ef9cdeb06e` |
| macOS / 1.2 | `sign_tool_v1.2_mac.zip` | `30ee08cb35681b735f1636bcc9215af64c4b6b5ca303a0889509be32209ea8ed` |

[GitHub · catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json) · [SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## Documents et chiffres de sources {#source-documents-and-figures}

- sign_tool用户使用手册.pdf

## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [Guide d'application de démarrage sécurisé de la puce de roche complète : signature, eFuse, OTP et vérification](/fr/articles/105-rockchip-secure-boot/)
- [Guide de développement de démarrage sécurisé Linux Rockchip](/fr/articles/203-rockchip-linux-secure-boot/)
- [EfuseTool 1.42 : préparer une station de ravitaillement sécurisée de démarrage traçable](/fr/articles/rockchip-tool-efuse-tool/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
