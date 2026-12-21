---
title: 'SecureBootTool 1.85: comprendre un flux de travail historique de Rockchip Secure Boot'
description: SecureBootTool appartient à une chaîne d'outils de sécurité historique Rockchip. Sa note d'application groupée couvre la signature, la fourniture de eFuse, les mises à jour et les tests du firmware.
excerpt: SecureBootTool appartient à une chaîne d'outils de sécurité historique Rockchip. Sa note d'application groupée couvre la signature, la fourniture de eFuse, les mises à jour et les tests du firmware.
translation_key: rockchip-tool-secureboot-tool
slug: rockchip-tool-secureboot-tool
lang: fr
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Outils
- Outil de saisie sécurisé
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![Outil de saisie sécurisé](/assets/rockchip-tools/flows/secureboot-tool-en.svg)

## Note d'application historique de Secure Boot V1.2 {#historical-secure-boot-application-note-v12}

Ce manuel 2016 énumère RK3126, RK3128, RK3228, RK3288 et RK3368; il ne s'agit pas d'une configuration générique RK35xx. Les fonctionnalités comprennent Secure Boot ROM, SHA256/SHA160, RSA2048/RSA1024, la vérification OTP des clés publiques RSA et les mises à jour Secure Boot Rockusb. Versions minimums: Minichargeur 2.19, U-Boot 2.17, EfuseTool 1.35, SecureBootTool 1.75 et RKBatchTool 1.8.

### 1. Configuration de la chaîne de confiance et de la signature {#1-trust-chain-and-signing-configuration}

Le diagramme original ci-dessous montre la vérification à travers ROM, images de démarrage et étapes ultérieures. Dans l'outil Windows, choisissez la puce, en utilisant d'autres pour les puces antérieures au 3188, puis le niveau eFuse ou le mode logiciel. La source énumère les 3128, 3288, 3228 et 3368 pour le support de niveau eFuse, à l'exclusion des autres puces plus anciennes. L'interface utilisateur utilise le chiffrement de mot; ne confondez pas la vérification de signature avec la confidentialité du firmware.

3188 et les touches loaderex=false et 1024 bits. Pour 3128/3288/3228/3368, utilisez les versions suivantes avec le chargeur/U-Boot minimum ci-dessus. La clé accepte seulement 1024 ou 2048.

```ini
[Options]
Loaderex=true
Key=2048
```

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p05-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p05-f01.webp" alt="Désignation et flux de vérification des images de démarrage" width="1248" height="815" style="width:100%;max-width:1248px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 1: Signalisation et flux de vérification des images de démarrage</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p06-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p06-f01.webp" alt="Fenêtre principale SecureBootTool" width="900" height="600" style="width:100%;max-width:900px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 2: Fenêtre principale SecureBootTool</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p07-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p07-f01.webp" alt="Sélectionnez la puce cible" width="256" height="71" style="width:100%;max-width:256px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 3: Sélectionner la puce cible</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p07-f02.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p07-f02.webp" alt="Sélectionnez le mode eFuse ou logiciel" width="216" height="84" style="width:100%;max-width:216px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 4: Sélectionner eFuse ou mode logiciel</strong></figcaption>
</figure>

### 2. Générer, enregistrer et charger les clés RSA {#2-generate-save-and-load-rsa-keys}

La source nécessite une paire de clés par conception de produit, réutilisée pour le firmware ultérieur et sauvegardée séparément. Générer, confirmer et enregistrer, puis charger à partir de cet endroit. Les clés OpenSSL `.pem` RSA2048 sont prises en charge. Perdre des clés peut empêcher les mises à jour et la récupération signées futures. Les captures d'écran montrent le flux de travail, et non un système de gestion des clés de production.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p09-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p09-f01.webp" alt="Confirmer l'enregistrement de la paire de clés générée" width="897" height="594" style="width:100%;max-width:897px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 5: Confirmer l'enregistrement de la paire de clés générée</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p10-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p10-f01.webp" alt="Choisissez le répertoire de stockage des clés" width="906" height="596" style="width:100%;max-width:906px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 6: Choisir le répertoire de stockage des clés</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p11-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p11-f01.webp" alt="Charger le fichier privé-clé enregistré" width="969" height="775" style="width:100%;max-width:969px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 7: Chargez le fichier privé enregistré</strong></figcaption>
</figure>

### 3. Préparer et signer le firmware {#3-prepare-and-sign-firmware}

boot.img et recovery.img doivent inclure le noyau. La capture d'écran du terminal source démontre ce qui suit pour RK3288 Android 4.4; le firmware NAND a également besoin de minichargeur et uboot.img. Chargez la clé RSA enregistrée, sélectionnez et signez le firmware, et conservez le résultat de succès. Le module initial reprend le numéro 3.5; le flux de travail est commandé ici.

```text
./mkimage.sh ota
TARGET_PRODUCT=rk3288
TARGET_HARDWARE=rk30board
system filesystem is ext4
make ota images...
create boot.img with kernel... done.
create recovery.img with kernel... done.
create misc.img.... done.
```

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p12-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p12-f01.webp" alt="Construisez des images de démarrage et de récupération contenant le noyau" width="728" height="161" style="width:100%;max-width:728px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 8: Construire des images de démarrage et de récupération contenant le noyau</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p07-f03.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p07-f03.webp" alt="Commencez à signer avec le logiciel de signature Firmware" width="222" height="60" style="width:100%;max-width:222px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 9: Commencez à signer avec le logiciel de signalisation</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p13-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p13-f01.webp" alt="Sélectionnez le firmware à signer" width="963" height="784" style="width:100%;max-width:963px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 10 : Sélectionner le firmware à signer</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p14-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p14-f01.webp" alt="firmware signature succès prompt" width="888" height="594" style="width:100%;max-width:888px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 11 : Suggestion de succès de la signature du firmware</strong></figcaption>
</figure>

### 4. Programmation eFuse {#4-efuse-programming}

Ouvrez l'outil eFuse, sélectionnez le micrologiciel de production signé et appuyez sur Démarrer. Un appareil vide se met en marche sur USB dans `maskromrockusb`, déclenchant la programmation automatique; plusieurs appareils sont pris en charge. RK312X a besoin d'un appareil avec une puissance eFuse séparée, alors que RK3288 PCPA fournit une puissance contrôlée par logiciel. Avant un lot, programmez un appareil, mettez à niveau le firmware signé et vérifiez toutes les fonctions. eFuse est une fourniture irréversible, et non une procédure pour tester de façon occasionnelle sur une carte normale.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p15-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p15-f01.webp" alt="Ouvrir l'outil eFuse" width="1224" height="744" style="width:100%;max-width:1224px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 12 : Ouvrir l'outil eFuse</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p16-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p16-f01.webp" alt="Sélectionnez le firmware de production signé" width="1206" height="792" style="width:100%;max-width:1206px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 13: Sélectionner le micrologiciel de production signé</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p17-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p17-f01.webp" alt="Démarrez l'outil et attendez l'appareil" width="1303" height="789" style="width:100%;max-width:1303px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 14: Démarrer l'outil et attendre le périphérique</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p18-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p18-f01.webp" alt="Inspecter le résultat de la programmation eFuse" width="868" height="657" style="width:100%;max-width:868px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 15: Inspecter le résultat de la programmation eFuse</strong></figcaption>
</figure>

### 5. Mettre à niveau et vérifier {#5-upgrade-and-verify}

Mise à niveau du firmware signé avec l'outil de production correspondant. La source indique que Secure Boot n'est pas activé sans la programmation eFuse. Son test négatif écrit un firmware non signé: boot devrait échouer, rester dans `maskromrockusb`, et signaler une erreur d'outil après la mise à niveau de Loader. Les captures d'écran originales suivent; ce ne sont pas des mesures ArmSoM.

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p20-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p20-f01.webp" alt="Chargez le firmware signé dans l'outil de lot" width="868" height="682" style="width:100%;max-width:868px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 16: Charger le micrologiciel signé dans l'outil de lot</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p21-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p21-f01.webp" alt="Mise à niveau réussie du logiciel de vérification signé" width="868" height="683" style="width:100%;max-width:868px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 17: Mise à niveau réussie du logiciel de vérification signé</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p22-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p22-f01.webp" alt="Vérification négative avec firmware non signé" width="868" height="682" style="width:100%;max-width:868px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>Figure 18: Vérification négative avec firmware non signé</strong></figcaption>
</figure>

### 6. Erreurs courantes {#6-common-errors}

Pour les erreurs de programmation eFuse, vérifiez la puissance et si l'appareil a déjà été fourni. Ne pas dépanner en écrivant à plusieurs reprises; conserver les clés, la version du firmware, la puce cible et les enregistrements d'exploitation et consulter la documentation correspondante de puce.

## Applicabilité et vérification {#applicability-and-verification}

Il s'agit d'un flux de travail basé sur la documentation pour la collection d'outils fournie. Confirmez le tableau exact, SoC, support, SDK/BSP et l'architecture hôte avant de l'utiliser. Aucun flash, provisionnement, écriture de registre ou essais matériels n'ont été effectués. La disponibilité du paquet n'établit pas de support pour chaque produit ArmSoM.

## Répertoire des outils GitHub, versions et SHA-256 {#github-tool-directory-versions-and-sha-256}

Ouvrez le répertoire GitHub correspondant, sélectionnez l'hôte/version requis, puis vérifiez le hash du fichier et extraire le répertoire complet. Liens ci-dessous les répertoires de dépôt ouverts.

[Ouvrir le répertoire des outils sur GitHub](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/secureboot-tool)

| Plateforme / version | Fichier | SHA-256 |
|---|---|---|
| Hôte à vérifier / 1.85 | `SecureBootTool_v1.85_foruser.zip` | `d241ccc7503a3202c68a036f51cdd7f5d2db2a7594eb749ec19e2ffb2c67681a` |

[GitHub · catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json) · [SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## Documents et chiffres de sources {#source-documents-and-figures}

- Rockchip Secure Boot Application Note_v1.2_20160202.pdf

## Continuer avec le flux de travail connexe {#continue-with-the-related-workflow}

- [Guide d'application de démarrage sécurisé de la puce de roche complète : signature, eFuse, OTP et vérification](/fr/articles/105-rockchip-secure-boot/)
- [Guide de développement de démarrage sécurisé Linux Rockchip](/fr/articles/203-rockchip-linux-secure-boot/)
- [rk_sign_tool et sign_tool: préparer et vérifier le firmware Rockchip signé](/fr/articles/rockchip-tool-rk-sign-tool/)
- [EfuseTool 1.42 : préparer une station de ravitaillement sécurisée de démarrage traçable](/fr/articles/rockchip-tool-efuse-tool/)
- [Téléchargement de l'outil Rockchip et indice de flux de travail](/fr/articles/rockchip-tools-download-guide/)

## Trouver la documentation de carte ArmSoM correcte {#find-the-correct-armsom-board-documentation}

Pour les exigences de la carte et de la carte porteuse, utilisez le manuel du produit en premier. Les liens ci-dessous sont des références de plateforme, et non une déclaration que cet outil archivé a été validé sur ces produits.

[Les Docs ArmSoM](https://docs.armsom.org/) · [Sige7](https://www.armsom.org/sige7) / [Docs](https://docs.armsom.org/armsom-sige7) · [CM5](https://www.armsom.org/cm5) / [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
