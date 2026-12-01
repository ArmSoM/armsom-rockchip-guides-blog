---
title: 'Protection contre les pertes de puissance de puces de roche: guide complet eMMC/UFS, seuil de protection et de remise en marche du PCIC'
description: 'Protection contre les pertes de puissance de puces de roche: eMMC/UFS complet, guide de seuil et de réinitialisation du PCIC — RK806, RK817/RK809, RK801, RK805; V1.0.0.'
translation_key: 098-rockchip-power-loss-protection
slug: 098-rockchip-power-loss-protection
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: power
products: []
tags:
- ArmSoM
- Rockchip
- eMMC
- UFS
- PMIC
- RK3588
excerpt: 'Protection contre les pertes de puissance de puces de roche: eMMC/UFS complet, guide de seuil et de réinitialisation du PCIC — RK806, RK817/RK809, RK801, RK805; V1.0.0.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Protection contre les pertes de puissance de puces de roche: guide complet eMMC/UFS, seuil de protection et de remise en marche du PCIC

Cet article préserve le corps technique complet de la source chinoise RK-KF-YF-C45 / V1.0.0. Aucun PDF en anglais correspondant n'a été fourni; l'anglais, le russe et l'allemand traduisent entièrement l'original chinois. La source n'a pas d'images techniques indépendantes; les correctifs sont modifiables, pas de chiffres anglais supposés. La source énumère -tous les produits - sans une version spécifique du noyau, mais cela n'établit pas l'applicabilité à chaque ArmSoM. Il s'agit d'une référence de plate-forme uniquement : vérifier le tableau actuel SoC, modèle et câblage PMIC, la liste de support eMMC/UFS, la désintégration de la tension d'alimentation, le timing de remise, SDK/BSP, U-Boot et branche noyau. Le chemin DTS RK3588 original est un exemple de fournisseur, pas un patch universel ou certifié par ArmSoM. Aucune perte de puissance matérielle, aucune fiabilité des données ou mesure de seuil n'a été effectuée.

> Évaluer le matériel avant de changer de seuil: une configuration incorrecte de sous-tension-reset peut provoquer la réinitialisation des boucles ou la corruption des données. Aucun correctif, aucun clignotant firmware ou test de perte de puissance ne sont exécutés ici. La formulation source -3.2V par défaut seuil - - - diffère de l'ancienne valeur de patch de 2700mV ; les deux sont conservés et documentés, non réconciliés silencieusement.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerneau de puces de roche](https://github.com/rockchip-linux/kernel) · [NOTES EDITORIELS](/docs/rockchip-power-loss-protection/EDITORIAL-NOTES.md)

## 1. Présentation {#1-introduction}

Ce document fournit aux concepteurs de systèmes embarqués, d'équipements industriels et d'électronique grand public des systèmes de mise en œuvre pour protéger les données dans le stockage eMMC/UFS pendant une perte de puissance inattendue.

Pour les modèles marqués dans la liste de support comme nécessitant une tension de remise à zéro plus élevée de perte de puissance, appliquer le schéma d'alimentation approprié ci-dessous.

Les modèles non marqués qui connaissent des problèmes de perte de puissance imprévus peuvent également faire référence à ces mécanismes de mise en œuvre.

## 2. Systèmes de protection contre les pertes de puissance {#2-power-loss-protection-schemes}

Les appareils eMMC et UFS sélectionnés doivent être des modèles sur la liste de support publiée par Rockchip pour s'assurer qu'ils ont passé des tests de fiabilité de puissance-perte inattendue.

Lorsque la perte de puissance inattendue se produit, le réinitialisation du contrôleur alors que eMMC (ou UFS) VCC reste dans sa plage normale réduit la consommation d'énergie du système et prolonge le temps de désintégration du VCC. Le contrôleur arrête également d'envoyer des données à eMMC (ou UFS), évitant ainsi les erreurs d'écriture ou d'adresse.

### 2.1 RK806 {#21-rk806}

Modifier le DTS du noyau pour augmenter la tension d'arrêt (`shutdown_voltage_threshold`) à 3.2V. Lorsque l'entrée de PMIC tombe sous 3.2V (appelé le seuil de défaut --) dans la source, le PMIC réinitialise automatiquement le contrôleur.

Voici un correctif de référence; différents projets nécessitent des modifications à différents fichiers:

```diff
diff --git a/arch/arm64/boot/dts/rockchip/rk3588-rk806-single.dtsi b/arch/arm64/boot/dts/rockchip/rk3588-rk806-single.dtsi
index 62f3403789b7..df6c601a468b 100644
--- a/arch/arm64/boot/dts/rockchip/rk3588-rk806-single.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588-rk806-single.dtsi
@@ -30,7 +30,7 @@ rk806single: rk806single@0 {
                /* 2800mv-3500mv */
                low_voltage_threshold = <3000>;
                /* 2700mv-3400mv */
-               shutdown_voltage_threshold = <2700>;
+               shutdown_voltage_threshold = <3200>;
                /* 140 160 */
                shutdown_temperture_threshold = <160>;
                hotdie_temperture_threshold = <115>;
```

### 2.2 RK817/RK809 {#22-rk817rk809}

Appliquer le correctif suivant à U-Boot : lorsque la tension d'entrée du PMIC tombe sous 3.2V (la source appelle cela le seuil de - par défaut), le PMIC réinitialise automatiquement le contrôleur.

```diff
From 571669bdf3facc1d25f746630dd42236ffb55811 Mon Sep 17 00:00:00 2001
From: Shengfei Xu <xsf@rock-chips.com>
Date: Tue, 27 May 2025 17:52:50 +0800
Subject: [PATCH] pmic: rk8xx: rk809/rk17: Configure low-voltage shutdown
 threshold
Set low-voltage shutdown threshold to 3200mV
Change-Id: Icdf6b8cfdae9a91d6c7d71ee0e1130968804a3e6
Signed-off-by: Shengfei Xu <xsf@rock-chips.com>
---
 drivers/power/pmic/rk8xx.c | 2 +-
 include/power/rk8xx_pmic.h | 2 +-
 2 files changed, 2 insertions(+), 2 deletions(-)
diff --git a/drivers/power/pmic/rk8xx.c b/drivers/power/pmic/rk8xx.c
index 0820881a80c..da92ea4e36e 100644
--- a/drivers/power/pmic/rk8xx.c
+++ b/drivers/power/pmic/rk8xx.c
@@ -172,7 +172,7 @@ static struct reg_data rk817_init_reg[] = {
  * the under-voltage protection will shutdown the LDO3 and reset the PMIC
  */
    { RK817_BUCK4_CMIN, 0x6e, 0x6e},
-   { RK817_PMIC_SYS_CFG1, 0x20, 0x70},
+   { RK817_PMIC_SYS_CFG0, 0x24, 0x7f},
    /* Set pmic_sleep as none function */
    { RK817_PMIC_SYS_CFG3, 0x00, 0x18 },
    /* GATE pin function: gate function */
diff --git a/include/power/rk8xx_pmic.h b/include/power/rk8xx_pmic.h
index 068f009942c..edf90d33513 100644
--- a/include/power/rk8xx_pmic.h
+++ b/include/power/rk8xx_pmic.h
@@ -213,7 +213,7 @@ enum {
 #define RK8XX_ID_MSK   0xfff0
 #define RK817_PMIC_CHRG_TERM   0xe6
-#define RK817_PMIC_SYS_CFG1    0xf1
+#define RK817_PMIC_SYS_CFG0    0xf1
 #define RK817_PMIC_SYS_CFG3    0xf4
 #define RK817_GPIO_INT_CFG 0xfe
---
2.34.1
```

### 2.3 RK801 {#23-rk801}

Réinitialiser le contrôleur lorsque l'alimentation tombe sous 3.6V est déjà supporté par défaut; aucune mise à jour du patch n'est nécessaire.

### 2.4 RK805 {#24-rk805}

RK805 ne supporte pas la remise en fonction du contrôleur à basse tension. Il n'est pas recommandé d'utiliser des dispositifs eMMC (UFS) marqués dans la liste de support comme nécessitant une plus grande tension de remise à zéro.

### 2.5 Réinitialisation externe IC {#25-external-reset-ic}

Le régulateur de réinitialisation contrôle l'alimentation du VCC eMMC. Sélectionnez un régulateur de réinitialisation avec une tension seuil ≥2.93V. Lorsque le régulateur de réinitialisation est placé sous 2.93V, le régulateur de réinitialisation est immédiatement réinitialisé.

### 2.6 Alimentation électrique de secours {#26-backup-power-supply}

Les systèmes avec une batterie de secours ou un condensateur peuvent surveiller les baisses de tension en temps réel et déclencher la séquence d'arrêt normale pour assurer la sécurité des données.

Aucune mise à jour supplémentaire du patch n'est requise.

### 2.7 Autres systèmes d'alimentation électrique {#27-other-power-supply-schemes}

Si la perte de puissance ne peut être détectée et que le contrôleur ne peut pas être réinitialisé, il n'est pas recommandé d'utiliser les dispositifs eMMC (UFS) marqués dans la liste de support comme nécessitant une tension de réinitialisation plus élevée.

{% endraw %}
