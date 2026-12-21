---
title: 'Rockchip PLL Spread Spectrum : Guide EMI, SSMOD et SSCG'
description: 'Référence de configuration à spectre étalé Rockchip PLL : paramètres, exemples de registres, modifications U-Boot/noyau, limites de gigue et de stabilité.'
translation_key: 035-rockchip-pll-spread-spectrum
slug: 035-rockchip-pll-spread-spectrum
lang: fr
date: '2026-10-15'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products:
- Sige7
- Sige5
- CM5
- AIM7
- AIM5
tags:
- PLL
- SSCG
- SSMOD
- EMI
- RK3588
- RK3576
keywords: ArmSoM Rockchip PLL spectre de diffusion SSCG SSMOD EMI RK3588 RK3576
excerpt: Paramètres complets, registre et référence des risques pour la synchronisation à spectre étalé Rockchip PLL.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# Rockchip PLL Spread Spectrum : Guide EMI, SSMOD et SSCG

Il s'agit d'une référence de plateforme dérivée de source, et non d'un rapport de validation ArmSoM. Il s'applique au niveau SoC/BSP aux cartes utilisant un SoC documenté, y compris Sige7/AIM7 (RK3588) et Sige5/CM5/AIM5 (RK3576). Confirmer la carte exacte du registre CRU, l'arbre parent PLL, les consommateurs en aval et le firmware/kernel de démarrage publié avant d'écrire un registre. Aucune mesure de l'IME, de la stabilité ou de la certification n'a été effectuée.

Source : *Explication détaillée de la fonction d'étalement de fréquence Rockchip PLL*, V1.8.0, 16/04/2025. La source chinoise compte 13 pages ; La source anglaise comporte 12 pages car son historique de révision est séparé. Les pages chinoises 6 à 7 et les pages anglaises 5 à 6 contiennent les diagrammes sources correspondants. La couverture/le matériel juridique, le public visé et l’historique des révisions sont omis. [Notes éditoriales](/docs/rockchip-pll-ssmod-clock/EDITORIAL-NOTES.md).

## 1. Concept de spectre de propagation {#1-spread-spectrum-concept}

Les fronts d'horloge sont souvent les signaux à la fréquence la plus élevée dans un système et une source courante d'interférences électromagnétiques. La génération d'horloge à spectre étalé (SSCG/SSG) module la fréquence d'horloge pour distribuer l'énergie qui autrement se concentrerait dans une bande de fréquence étroite ; cela réduit les pics fondamentaux et les harmoniques impaires. Il s'agit d'une technique au niveau du système car les données synchrones, les signaux d'adresse et de contrôle sont modulés avec la source d'horloge.

![Diagramme de la source: principe SSG](/docs/rockchip-pll-ssmod-clock/assets/Rockchip_Developer_Guide_Pll_Ssmod_Clock_EN-p5-X42.webp)

### 1.1 Paramètres {#11-parameters}

- **Taux de modulation** : la vitesse de sortie de la fréquence dans la plage configurée. Il devrait être bien inférieur à la fréquence de l'horloge source pour éviter les problèmes de configuration/d'attente, mais au-dessus de la région audible 20 Hz–20 kHz. La source indique une plage typique de 30–120 kHz.
- **Profondeur de modulation** : écart de fréquence par rapport à la fréquence source, exprimé en pourcentage. Une plus grande profondeur réduit généralement les pics EMI mais doit rester dans les limites de ce que le système peut tolérer.

![Diagramme de la source: pics EMI à différentes profondeurs de modulation](/docs/rockchip-pll-ssmod-clock/assets/Rockchip_Developer_Guide_Pll_Ssmod_Clock_EN-p6-X48.webp)

## 2. Configuration des paramètres PLL {#2-pll-parameter-configuration}

### 2.1 LLP générales (sauf RK3588) {#21-general-plls-except-rk3588}

1. Activer le mode fractionnaire : définissez `dsmpd = 0`. Une PLL sans mode fractionnaire ne prend pas en charge l'étalement du spectre.
2. Définissez `ssmod_reset = 0`, `ssmod_disable_sscg = 0` et `ssmod_bp = 0`.
3. Réglez l'amplitude avec `ssmod_spread = n`, `n = 0…0x1f` ; `n` représente `0.n%`.
4. Réglez le taux avec `ssmod_divval = n`, `n = 0…0xf`.

```text
spread-spectrum rate (Hz) = 24000000 / refdiv / 128 / n
```

`refdiv` est un paramètre PLL, normalement 1 selon la source; vérifier la cible TRM. RK3399 seul nécessite une table vectorelle externe: set `ssmod_sel_ext_wave = 1` et `ssmod_ext_maxaddr = 0xff`.

### 2.2 PLL RK3588 {#22-rk3588-plls}

- Définissez `sscg_en = 1` pour activer le mode tramé (`0` le désactive).
- Réglez l'amplitude en utilisant `mrr = 0…63` ; formule source : `MR = mfr * mrr / m / 32`.
- Réglez le taux en utilisant `mfr = 0…255` ; formule source : `MF = Fin / p / mfr / 32`.
- Définissez `sel_pf` : `0` spread vers le bas, `1` spread vers le haut, `1x` spread central. La source recommande généralement un écart central en raison de la gigue.

## 3. Enregistrer des exemples {#3-register-examples}

Ces exemples sont des commandes sources et non des recettes universelles sûres. Les adresses, les PLL cibles et les codages de bits sont spécifiques au SoC.

```sh
# RK3399 GPLL
io -4 0xff760094 0x00010001
io -4 0xff760090 0x1f000100
io -4 0xff760090 0x00f000f0
io -4 0xff760094 0xff00ff00
io -4 0xff76008c 0x00080000
io -4 0xff760090 0x00070000

# RK3328 CPLL / PX30 GPLL / RK3308 VPLL0 / RV1126 HPLL / RK1808 GPLL
# use each target's CRU base address; amplitude is 0x1f000800,
# rate is 0x00f00060, then fractional mode and SSMOD enable.

# RK356X GPLL
io -4 0xfdd2004c 0x1f000800
io -4 0xfdd2004c 0x00f00060
io -4 0xfdd20044 0x10000000
io -4 0xfdd2004c 0x00070000

# RK3588 GPLL
io -4 0xfd7c01cc 0x00ff000c
io -4 0xfd7c01cc 0x3f000500
io -4 0xfd7c01cc 0xc0008000
io -4 0xfd7c01d0 0x00010001

# RK3576 GPLL
io -4 0x272001cc 0x00ff000c
io -4 0x272001cc 0x3f000500
io -4 0x272001cc 0xc0008000
io -4 0x272001d0 0x00010001
```

La source donne également des exemples équivalents de PLL-général pour RK3528 (`0xff4a006c`/`0xff4a0064`), RK3562 (`0xff10006c`/`0xff100064`), RK2118 V0PLL (`0x50b1002c`/`0x50b10024`), RV1103B (`0x2006006c`/`0x20060064`), RK3506 (`0xff9b000c`/`0xff9b0004`) et RV1126B/RV1126B-P (`0x2000002c`/`0x20000024`). Leurs séquences conservent la même amplitude/taux/mode fractionnel/enable indiqué ci-dessus; utilisez le PDF source et le TRM cible pour chaque valeur d'écriture complète. RK3036, RK312X, RK322X, RK3188, RK3288 et RK3368 ne prennent pas en charge cette fonction selon la source.

Le taux suggéré est de 30 kHz. La source ne donne aucune amplitude universelle : la déterminer par mesure en laboratoire et certification EMI. Les LPL similaires nécessitent l'adresse de base de la LPL correspondante, et non des adresses copiées.

## 4. Configuration persistante {#4-persistent-configuration}

Lorsque les paramètres sont réglés, configurez-les tôt. Pour RK3399 la source affiche U-Boot écrit dans `drivers/clk/rockchip/clk_rk3399.c` et le noyau écrit dans `drivers/clk/rockchip/clk-rk3399.c`, après initialisation de l'horloge et avant d'enregistrer le fournisseur. Pour DPLL/DDR SSC, appliquez-le dans le chargeur: changer l'horloge DDR ailleurs peut rendre le système instable ou s'écraser.

Séquence U-Boot de RK3399 représentative:

```c
writel(0x1f001f00, &priv->cru->dpll_con[4]);
writel(0x00f00060, &priv->cru->dpll_con[4]);
writel(0x7f002700, &priv->cru->dpll_con[5]);
writel(0x00080000, &priv->cru->dpll_con[3]);
writel(0x00070000, &priv->cru->dpll_con[4]);
writel(0x00010001, &priv->cru->dpll_con[5]);
```

## 5. Limites techniques et validation {#5-engineering-limits-and-validation}

SSCG n'est pas approprié pour certaines horloges sensibles à la précision, notamment Ethernet et CAN. Cela introduit une gigue et peut provoquer des erreurs de configuration/maintien, des taux d'erreur élevés ou une perte de verrouillage PLL. La source estime la gigue de période ajoutée à moins de 0,05 % environ, mais cela ne constitue pas une garantie au niveau de la carte.

Le fait de permettre à PLL SSC affecte toutes les aiguilles d'une montre en dessous de cette dernière. Les consommateurs partagés comme eMMC et SDIO peuvent avoir des besoins EMI différents, donc choisir un compromis seulement après avoir validé les deux. DDR, USB, SDIO, I2C, SPI, I2S, USB3.0, PCIe et eDP peuvent définir les exigences SSC; utiliser leurs spécifications. Activer SSC seulement lorsque nécessaire, et utiliser la plus petite profondeur qui satisfait EMI. USB2.0 peut échouer les tests de fréquence après SSC; la taille du tampon élastique PHY affecte la tolérance. Traiter chaque projet comme un cas distinct de stabilité et de compatibilité.
{% endraw %}
