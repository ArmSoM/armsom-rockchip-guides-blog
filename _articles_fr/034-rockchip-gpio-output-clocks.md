---
title: 'Horloges de sortie Rockchip GPIO : mappage des broches, DTS et procédures de test'
description: Référence de sortie d'horloge Rockchip GPIO pour pinmux, fréquences d'horloge prises en charge, configuration DTS et exemples de tests spécifiques au SoC.
translation_key: 034-rockchip-gpio-output-clocks
slug: 034-rockchip-gpio-output-clocks
lang: fr
date: '2026-10-15'
author: Rédaction ArmSoM · documentation source Rockchip
category: hardware
products:
- Sige7
- Sige5
- CM5
- AIM7
- AIM5
tags:
- Rockchip
- GPIO
- sortie d'horloge
- pinmux
- DTS
keywords: ArmSoM Rockchip GPIO sortie horloge pinmux RK3588 RK3576
excerpt: Mappage des broches d'horloge de sortie GPIO spécifique au SoC, modèles DTS et étapes de validation sécurisées.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Horloges de sortie Rockchip GPIO : mappage des broches, DTS et procédures de test

Cette référence dérivée de la source est basée sur *Rockchip Gpio Output Clocks*, V1.4.0 (2025-04-16). Ce n'est pas un rapport de validation matérielle ArmSoM. Il documente les documents RK3399, RK1808, RK3328, RK3308, RV1126, PX30, RK3566/RK3568, RK3588, RK3528, RK3576, RK2118 et RV1126B/RV1126B-P. Confirmez le schéma de carte, le routage des connecteurs, le domaine de tension IO, la propriété de la broche, le BSP libéré et la cible SoC TRM avant d'activer toute sortie. Aucun résultat de forme d'onde, d'intégrité du signal ou de compatibilité périphérique n'est demandé pour les panneaux ArmSoM.

La source anglaise compte 29 pages. Il ne contient aucun élément de figure extractible. Les documents juridiques/de contact de couverture, le public visé et l’historique des révisions sont intentionnellement omis. [Notes éditoriales](/docs/rockchip-gpio-output-clocks/EDITORIAL-NOTES.md).

## 1. Dans quel cas GPIO montre-t-il une sortie {#1-what-gpio-clock-output-is-for}

Une IO SoC peut émettre une horloge de référence interne sélectionnée pour remplacer un oscillateur externe et réduire les circuits périphériques. Cela ne fonctionne que lorsque les trois conditions sont remplies:

1. L'IOMUX de la broche sélectionnée prend en charge cette fonction de sortie d'horloge.
2. La source d'horloge et le débit sont configurés pour le consommateur prévu.
3. Le réglage du lecteur IO et le chemin électrique de la carte produisent une forme d'onde acceptable.

La source identifie le contournement direct du cristal 24 MHz comme l'option de la meilleure qualité lors du remplacement d'un cristal 24 MHz. Une sortie de diviseur PLL peut être de moindre qualité ; les limites de l'horloge de référence du périphérique déterminent s'il est utilisable. Ne déduisez pas une force d'entraînement sûre de ce document - mesurez sur la carte réelle.

## 2. Correspondance matérielle {#2-hardware-correspondence}

| SoC | Nom de l'horloge | GPIO | Fréquences prises en charge dans la source |
|---|---|---|---|
| RK3288 | `SCLK_TESTOUT` | GPIO0_C1 | 24 MHz, 32 kHz |
| RK3328 | `SCLK_TESTOUT` | GPIO1_A6 | 24 MHz, 32 kHz |
| PX30 | `SCLK_TEST_OUT` | GPIO1_D6 ou GPIO0_B5 | 24 MHz, 32 kHz |
| RK3308 | `SCLK_TESTOUT` | GPIO0_A4 | 24 MHz, 32 kHz |
| RV1108 | `SCLK_TESTOUT` | GPIO0_A6 | 24 MHz, 32 kHz |
| RV1126 | `SCLK_TESTOUT` | GPIO1_A4 | 24 MHz, 32 kHz |
| RK3368 | `SCLK_TESTOUT` | GPIO0_B0 | 24 MHz, 32 kHz |
| RK3399 | `SCLK_TESTOUT` | GPIO2_D1 ou GPIO0_B0 | 24 MHz, 32 kHz |
| RK3566/8 | `CLK_WIFI` | GPIO0_A0 | 24 MHz |
| RK3566/8 | `CLK_MAC0_OUT` | GPIO2_C1 | 24/25/50/125 MHz |
| RK3566/8 | `CLK_MAC1_OUT` | GPIO3_B0 ou GPIO4_B3 | 24/25/50/125 MHz |
| RK3566/8 | `CLK_CIF_OUT` | GPIO4_C0 | 24/27/37.125 MHz |
| RK3566/8 | `CLK_CAM0_OUT` | GPIO4_A7 | 24/27/37.125 MHz |
| RK3588 | `REFCLKOUT` | GPIO0_A0 | 24 MHz |
| RK3588 | `CLK_GMAC_50M` | GPIO4_C3 | 50/125 MHz |
| RK3588 | `REFCLK25M_ETH0` | GPIO4_B0 | 25/50 MHz |
| RK3588 | `CLK_DEEPSLOW` | GPIO2_C5 | 32 kHz |
| RK3588 | `CLK_MIPI_CAMARAOUT_M0..M4` | GPIO4_B1, GPIO1_B6/B7/D6/D7 | 24/27/37.125 MHz |
| RK3588 | `CLK_CIF_OUT` | GPIO4_B4 | 24/27/37.125 MHz |
| RK3588 | `REFCLK25M_ETH1` | GPIO3_A6 | 25/50 MHz |

| SoC | Horloge/sortie | GPIO | Fréquences prises en charge dans la source |
|---|---|---|---|
| RK3528 | `CLK_REFOUT` | GPIO0_A1 ou GPIO3_C3 | 24 MHz |
| RK3528 | `CLK_DEEPSLOW` | GPIO3_C3 ou GPIO1_C3 | 32 kHz |
| RK3528 | `CLK_TESTOUT` | GPIO2_A5 | Dépend de la configuration |
| RK3576 | `REF_CLK0/1/2_OUT` | GPIO0_A0/B4/B5 | 12/24/27/37.125 MHz |
| RK3576 | `CLK_32K_OUT` | GPIO0_A2 | 32 kHz |
| RK3576 | `ETH_CLK0/1_25M_OUT` | GPIO3_A4/GPIO2_D7; GPIO2_D6/GPIO1_D5 | 25/27/50/125 MHz |
| RK3576 | `VI_CIF_CLKOUT` | GPIO3_A2 | 24/27/37.125 MHz |
| RK3576 | `CAM_CLK0/1/2_OUT` | GPIO3_D7/GPIO2_D2; GPIO4_A0/GPIO2_D6; GPIO4_A1/GPIO2_D7 | 24/25/26/27/37.125/50 MHz |
| RK3576 | `UFS_REFCLK` | GPIO4_D1 | 24/26 MHz |
| RK2118 | `REF_CLK0/1_OUT` | GPIO3_B1 / GPIO0_A3 | 24/24.576/40/49.152/50 MHz |
| RK2118 | `ETH_CLK_25M_OUT` | GPIO0_A2 | 25/50 MHz |
| RK2118 | `OSC_CLK_OUT` / `CLK_32K` | GPIO0_B3 / GPIO0_A4 | bypass cristal / 32 kHz |
| RV1126B/P | `SAI0/1/2_MCLK` | GPIO7_A2/GPIO6_A4; GPIO1_B0/GPIO4_A3; GPIO3_B6/GPIO5_A3 | 12.288/24/24.576/49.152 MHz |
| RV1126B/P | `CAM_CLK0..3_OUT`, `VI_CIF_CLKOUT`, `ETH_CLK_25M_OUT` | broches alternatives définies par la source | 24/25/26/27/37.125/50 MHz |
| RV1126B/P | `CLK_32K_OUT` / `CLK_REFOUT` | GPIO0_A2 / GPIO0_A0 | 32 kHz / 24 MHz |

Le même pad peut apparaître sur plusieurs lignes. Pinmux, le routage des packages et des cartes sélectionnent la fonction réelle ; deux alternatives ne doivent pas être activées en même temps.

## 3. Modèle DTS {#3-dts-pattern}

Pour les sorties programmables prises en charge par la source, sélectionnez pinctrl, liez l'horloge prévue, définissez un parent si nécessaire et spécifiez le débit :

```dts
pinctrl-names = "default";
pinctrl-0 = <&test_clkout>;
assigned-clocks = <&cru SCLK_TESTOUT>;
assigned-clock-parents = <&xin24m>;
assigned-clock-rates = <24000000>;
clocks = <&cru SCLK_TESTOUT>;
clock-names = "soc_24M";
```

L'identificateur diffère par SoC (`SCLK_TEST_OUT`, `SCLK_TESTCLKOUT1/2`, `CLK_WIFI`, `CLK_CIFOUT_OUT` ou une sortie caméra/éthernet). Le groupe pinctrl est également SoC et spécifique à la carte. RK3528 est appelé spécialement: `CLK_TESTOUT` est réservé pour un auto-test interne; `CLK_REFOUT` est fixé à 24 MHz et ne peut être activé/désactivé que; `CLK_DEEPSLOW` est fixé à 32 kHz et ne supporte ni les changements de taux ni les changements de taux.

## 4. Exemples de tests d'exécution {#4-runtime-test-examples}

Utilisez debugfs uniquement sur une image de développement, et seulement après que la fonction d'horloge/nœud et de broche nommée ait été confirmée. Ces exemples de sources sont spécifiques au SoC.

```sh
# RK3399: select 24 MHz and enable testout1, then pinmux GPIO2_D1
echo 24000000 > /sys/kernel/debug/clk/clk_testout1_pll_src/clk_rate
echo 24000000 > /sys/kernel/debug/clk/clk_testout1/clk_rate
echo 1 > /sys/kernel/debug/clk/clk_testout1/clk_enable_count
io -4 0xff77e004 0x000c0008

# RK3566/RK3568: 25 MHz MAC0 output
echo 25000000 > /sys/kernel/debug/clk/clk_mac0_out/clk_rate
echo 1 > /sys/kernel/debug/clk/clk_mac0_out/clk_enable_count
io -4 0xfdc60048 0x00070003

# RK3588: 50 MHz GMAC output, 6.1-style prepare-enable node
echo 50000000 > /sys/kernel/debug/clk/clk_gmac_50m/clk_rate
echo 1 > /sys/kernel/debug/clk/clk_gmac_50m/clk_prepare_enable
io -4 0xfd5f8090 0xf0001000

# RK3576: 50 MHz Ethernet reference output
echo 50000000 > /sys/kernel/debug/clk/refclko25m_gmac0_out/clk_rate
echo 1 > /sys/kernel/debug/clk/refclko25m_gmac0_out/clk_prepare_enable
io -4 0x26044064 0x000f0003
```

Les séquences de commandes sources supplémentaires pour RK3288, RK3328, PX30, RK3308, RV110X, RV1126, RK3368, RK3528, RK2118 et RV1126B/P sont intentionnellement conservées comme matériaux sources spécifiques à SoC dans l'inventaire PDF jumelé plutôt que comme commandes multiplateformes. Ne collez pas de `io -4` écrire dans une adresse SoC non liée : la sémantique CRU/GRF, la masque d'écriture et la mise en page de champ diffèrent.

## 5. Notes de mise en œuvre du programme BSP {#5-bsp-implementation-notes}

La source ajoute un ID de fixation d'horloge, un tableau de nom parent et un pilote d'horloges Rockchip `GATE`/`MUX`/`COMPOSITE` (ou équivalent) au pilote d'horloge Rockchip pertinent, puis le renvoie à DTS. Voici un modèle représentatif :

```c
PNAME(mux_sclk_testout_p) = { "xin24m", "armclk", /* SoC-specific parents */ };
COMPOSITE(SCLK_TESTOUT, "sclk_testout", mux_sclk_testout_p,
          CLK_SET_RATE_NO_REPARENT, /* target SoC registers and fields */);
```

C'est un code de motif, non compilable pour chaque SoC. Utilisez la section patch exacte pour la génération du noyau cible, son en-tête de liaison et le pilote CRU. La source avertit de consulter la documentation pinctrl si le contrôle DTS n'est pas clair; sur les modèles riches en IO RK3568/RK3588, identifiez d'abord la correspondance horloge-IO valide et suivez l'exemple SoC.

## 6. Liste de contrôle pour la vérification {#6-verification-checklist}

1. Confirmez que le pad sélectionné est physiquement acheminé, inutilisé par le démarrage/débogage/stockage et dans un domaine de tension IO compatible.
2. Confirmez que pinctrl applique la fonction d'horloge, pas une fonction GPIO avec le même nom de pad.
3. Confirmez l'état parent/rate/enable en `clk_summary` avant de sonder.
4. Mesurez la fréquence, le rapport cyclique, l'amplitude et le comportement au démarrage au niveau de la broche périphérique, et pas seulement au niveau de la bille SoC.
5. Exécutez les tests de tolérance et de suspension/reprise du système du périphérique en aval. Pour Ethernet et audio, validez le comportement de liaison/verrouillage d'horloge sous charge.
