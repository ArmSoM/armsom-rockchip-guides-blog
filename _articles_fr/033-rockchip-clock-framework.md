---
title: 'Rockchip Clock Framework : PLL, DTS, API de pilote et débogage'
description: Une référence du framework d'horloge Rockchip dérivée des sources couvrant les PLL, la configuration de l'arbre d'horloge, les affectations DTS, les API Linux et les débogages.
translation_key: 033-rockchip-clock-framework
slug: 033-rockchip-clock-framework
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
- Rockchip
- horloge
- PLL
- arborescence des appareils
- Noyau Linux
keywords: ArmSoM Rockchip horloge cadre PLL DTS Linux horloge API RK3588 RK3576
excerpt: Référence de travail complète pour l'arborescence d'horloge Rockchip Linux, les affectations d'arborescence de périphériques et l'API d'horloge.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Rockchip Clock Framework : PLL, DTS, API de pilote et débogage

Il s'agit d'une référence de plate-forme dérivée de *Rockchip Clock Developer Guide*, V1.2.0 (2024-08-02), pas d'un rapport de validation ArmSoM. Il couvre le cadre documenté d'horloge de Rockchip Linux: RK303X/RK312X/RK322X/RK3288X/RK3328/RK3368/RK3399/RV1108/PX30 sur Linux 4.4/4.19/5.10; RV1126 et RK356X le 4.19/5.10; RK3588 et RV1103B le 5.10; et RK3576/RK3506 le 6.1. Appliquer sur un ArmSoM après avoir vérifié le SoC de ce tableau, a publié BSP, CRU/PMUCRU map, DTS et la chaîne de démarrage. Aucune fréquence, aucun résultat de jitter ou de puissance ci-dessous n'est une mesure matérielle ArmSoM.

La source chinoise fait 24 pages et la source anglaise fait 24 pages. Les chiffres de source chinoise sont utilisés en chinois ; Les chiffres anglais sont utilisés ici et en russe. Les mentions légales de couverture, les contacts, le texte destiné au public cible et les tableaux d'historique des révisions ont été supprimés. [Notes éditoriales](/docs/rockchip-clock/EDITORIAL-NOTES.md).

## 1. Modèle d'arbre-horloge {#1-clock-tree-model}

Le sous-système d'horloge n'est pas l'horloge de chronométrage Linux. Il s'agit du cadre hiérarchique qui fournit des horloges aux consommateurs SoC tels que les pilotes USB et périphériques. Un arbre d'horloge est construit à partir d'un oscillateur/cristal, de PLL, de diviseurs, de multiplexeurs, de portes et de blocs matériels consommateurs. Le schéma de plate-forme sélectionne les paramètres PLL, les horloges parents, les diviseurs et les multiplexeurs ; cela diffère selon le SoC.

Le flux de travail habituel est le suivant : activer ou désactiver une horloge, définir sa fréquence et choisir son parent. La source situe l'implémentation en `drivers/clk/rockchip/clk-rk3xxx.c` ; liaison des identifiants dans `include/dt-bindings/clock/rk3xxx-cru.h` ou `include/dt-bindings/clock/rockchip,rk3xxx-cru.h` ; Gestion spécifique au SoC dans `drivers/clk/rockchip/clk-xxx.c` ; et les API génériques sous `drivers/clk/`.

![Figure de la source des arbres horlogers](/docs/rockchip-clock/assets/Rockchip_Developer_Guide_Clock_EN-p6-X67.webp)

## 2. PLL, bus et portes {#2-pll-buses-and-gates}

| PLL | Rôle principal dans la source | Valeurs sources typiques |
|---|---|---|
| APLL | Processeur (`CLOCK_CORE`) | Changements avec la fréquence du processeur |
| DPLL | DDR (`CLOCK_DDR`) | Modifications avec les exigences DDR |
| GPLL | Repli bus/périphérique | 594 MHz ou 1200 MHz ; prend en charge les sorties de base 100/200/300/400 MHz |
| CPLL | GMAC/autre solution de secours ou LCDC | 400/500/800/1000 MHz dans les exemples |
| NPLL | Repli sur un autre appareil ou LCDC | Exemple 1188 MHz |

La source fournit des gammes de conception larges de 100–300 MHz pour ACLK, 50–150 MHz pour PCLK et 37–150 MHz pour HCLK. BUS contient normalement des dispositifs à basse vitesse tels que I2C/I2S/SPI, tandis que PERI sert couramment eMMC/GMAC/USB. Il ne s'agit pas d'une règle fixe : certains SoC donnent des ACLK indépendants à haute demande. RK3399 sépare `ACLK_PERIHP/HCLK_PERIHP/PCLK_PERIHP` à haute vitesse de `ACLK_PERILP0/HCLK_PERILP0/PCLK_PERILP0/HCLK_PERILP1/PCLK_PERILP1` à basse vitesse pour le contrôle de puissance.

Les portes sont comptées par référence parent/enfant. L'activation de la feuille marche automatiquement et active les parents ; un parent n'est fermé qu'une fois que tous les enfants concernés sont fermés. Un pilote doit donc contrôler son horloge de feuille documentée plutôt que de forcer une porte parent.

## 3. Configuration initiale de l'arbre d'horloge {#3-initial-clock-tree-configuration}

Après Linux 4.4, la route d'initialisation documentée est `of_clk_set_defaults()`. Il lit `assigned-clocks`, puis fait correspondre les entrées facultatives dans `assigned-clock-parents` et `assigned-clock-rates` par position. Les trois propriétés doivent rester individuelles ; une liste décalée applique silencieusement un paramètre prévu à la mauvaise horloge.

```dts
&cru {
        assigned-clocks = <&cru ACLK_VOP0>, <&cru HCLK_VOP0>,
                          <&cru PLL_GPLL>, <&cru PLL_CPLL>;
        assigned-clock-parents = <&cru VPLL>, <&cru VPLL>,
                                 <&cru GPLL>, <&cru GPLL>;
        assigned-clock-rates = <400000000>, <200000000>,
                               <594000000>, <800000000>;
};
```

Le fragment est abrégé à partir de l'exemple source RK3399 : utilisez les noms de liaison de la SoC actuelle et conservez des listes complètes. Une horloge non activée par défaut et non demandée par un consommateur peut être désactivée après l'initialisation. La source décrit trois exceptions intentionnelles :

- Ajoutez son nom à la liste SoC `*_critical_clocks` lorsqu'il doit rester activé.
- Utilisez `CLK_IGNORE_UNUSED` sur une définition de porte lorsqu'elle ne doit pas être désactivée pendant le nettoyage de l'horloge inutilisée ; son nombre d'activations visibles peut toujours être nul.
- Avec le noyau 6.1, utilisez les arguments de démarrage documentés `clk_gate.always_on=1 pm_domains.always_on=1` pour conserver toutes les horloges, ou utilisez `CLK_IS_CRITICAL` pour une définition sélectionnée. Garder toutes les horloges actives échange de la puissance contre la sécurité du diagnostic.

Les ID d'horloge sont définis par l'en-tête de liaison SoC. Dans `clk-rk3xxx.c`, les macros d'enregistrement courantes sont `GATE` (registre de porte et bit), `MUX` (sélecteur parent) et `COMPOSITE` (mux, diviseur et porte). N'inventez pas d'identifiants numériques à partir d'un autre SoC.

## 4. Intégration du pilote et API {#4-driver-integration-and-api}

Préférez une référence nommée DTS horloge. Le modèle TSADC de la source est :

```dts
clocks = <&cru SCLK_TSADC>, <&cru PCLK_TSADC>;
clock-names = "tsadc", "apb_pclk";
assigned-clocks = <&cru SCLK_TSADC>;
assigned-clock-rates = <750000>;
```

```c
#include <linux/clk.h>

dev->pclk = devm_clk_get(&pdev->dev, "tsadc");
dev->clk = devm_clk_get(&pdev->dev, "apb_pclk");
/* devm_clk_get(NULL, "g_p_saradc") is a legacy alternative when DTS has none. */
```

Les API pertinentes sont `devm_clk_get()`, `clk_get()/clk_put()`, `devm_clk_get_optional()`, `devm_clk_bulk_get()`, `devm_clk_bulk_get_all()`, `clk_prepare()/clk_unprepare()`, `clk_enable()/clk_disable()`, `clk_prepare_enable()/clk_disable_unprepare()`, `clk_get_rate()`, `clk_round_rate()` et `clk_set_rate()` (Hz). Les API gérées et groupées sont préférées le cas échéant.

`prepare`/`unprepare` peut dormir et ne doit pas fonctionner dans un contexte atomique; `enable`/`disable` sont des opérations atomiques. La paire combinée de préparation/activation est pratique seulement dans un contexte non-atomique. Chaque chemin acquis/enable nécessite le chemin de libération/désactivation correspondant, y compris la défaillance de la sonde et supprimer les chemins:

```c
thermal->num_clks = devm_clk_bulk_get_all(&pdev->dev, &thermal->clks);
if (thermal->num_clks < 1)
        return -ENODEV;
error = clk_bulk_prepare_enable(thermal->num_clks, thermal->clks);
/* ... */
clk_bulk_disable_unprepare(thermal->num_clks, thermal->clks);
```

## 5. Déboguement {#5-debugging}

Inspectez d’abord l’arborescence d’exécution :

```sh
cat /sys/kernel/debug/clk/clk_summary
cat /sys/kernel/debug/clk_saradc/clk_rate
echo 24000000 > /sys/kernel/debug/clk_saradc/clk_rate
echo 1 > /sys/kernel/debug/clk_saradc/clk_enable_count
echo 0 > /sys/kernel/debug/clk_saradc/clk_enable_count
# Kernel 6.1 source example:
echo 1 > /sys/kernel/debug/clk_saradc/clk_prepare_enable
echo 0 > /sys/kernel/debug/clk_saradc/clk_prepare_enable
```

Les nœuds Debugfs sont dépendants de la construction et du noyau; ne scriptent pas leur existence comme hypothèse de production. La source documente également les horloges sélectionnées en `TEST_CLK_OUT`, puis en positionnant ses mux, diviseur et porte dans CRU. Pour RK3399, les décalages illustrés sont CRU_MISC_CON `0x050c`, CRU_CLKSEL58_CON `0x01e8` et CRU_CLKGATE13_CON `0x0334`, ajoutés à la base opérationnelle. Confirmez le schéma de carte et SoC TRM avant d'effectuer une recherche de pin de sortie.

## 6. Contraintes liées à la LPL et à la conception des horloges {#6-pll-and-clock-design-constraints}

Le tableau source utilise `RK3036_PLL_RATE(rate, refdiv, fbdiv, postdiv1, postdiv2, dsmpd, frac)`. Ses formules sont les suivantes:

```text
VCO  = 24 MHz × FBDIV / REFDIV       (source range: 450–2200 MHz)
FOUT = VCO / POSTDIV1 / POSTDIV2
POSTDIV1 >= POSTDIV2
```

Exemple : `24 MHz × 99 / 2 = 1188 MHz`, puis `1188 / 2 / 1 = 594 MHz`. Un VCO plus grand réduit la gigue mais augmente la puissance ; un `REFDIV` plus petit raccourcit le temps de verrouillage PLL. Lorsqu'un taux cible est absent, les paramètres peuvent être calculés automatiquement, mais la source prévient que cela peut ne pas maximiser le VCO et n'est pas adapté lorsque la gigue PLL est importante.

L'affichage DCLK nécessite généralement une PLL dédiée car elle suit la résolution du panneau. La source map RK303X/RK312X/RK322X/RK3288X à CPLL, RK3368 à NPLL, RK3399 double affichage à CPLL/VPLL, RK3568 trois ports à HPLL/VPLL, RK3588 quatre ports à V0PLL plus deux PLL HDMI PHY, RK3576 trois ports à VPLL plus un PLL HDMI PHY et RK3506 à la division la plus proche pour un port. Sur RK3399, lier le HDMI VOP DCLK à VPLL et l'autre VOP à CPLL comme l'indique l'exemple DTS de la source; inverser les rôles seulement lorsque le routage réel de l'affichage le requiert.

Pour les diviseurs fractionnels I2S, UART et autres, la source exige que l'horloge fractionnée soit 20 fois sa fréquence mère. Cette relation crée une erreur de jitter et de fréquence importante. Ethernet a généralement besoin d'une horloge exacte 50 MHz pour Gigabit Ethernet et 125 MHz pour Ethernet 10 gigabits selon la source; utilisez un cristal externe si le plan PLL ne peut fournir la précision requise. Les références RK3576/RK3506 PLL peuvent utiliser l'entrée cristal originale ou l'entrée IO ajoutée pour la synchronisation audio; cette configuration nécessite une documentation BSP spécifique à SoC.

## 7. Déroulement sûr {#7-safe-workflow}

1. Commencez par le DTS et le pilote d'horloge publiés par la carte, et non par une adresse de registre copiée à partir d'un autre SoC Rockchip.
2. Identifiez le consommateur, le tarif demandé, la tolérance acceptable, les candidats parents et tous les consommateurs partagés.
3. Rendre les affectations DTS cohérentes en termes de position ; utilisez `clk_round_rate()` avant de valider un nouveau tarif.
4. Vérifiez le parent, le taux réel et activez le décompte jusqu'à `clk_summary` ; mesurez la sortie du test uniquement lorsque le pinmux et le schéma le rendent sûr.
5. Testez la suspension/reprise, le trafic périphérique, les modes d'affichage et la précision Ethernet/série. Considérez n'importe quel débit source comme un objectif et non comme une garantie au niveau de la carte.
