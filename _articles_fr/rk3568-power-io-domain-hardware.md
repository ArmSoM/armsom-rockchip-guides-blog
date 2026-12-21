---
title: 'RK3568 domaines puissance et IO: RK809-5, rails discrets et veille'
description: 'RK3568 domaines puissance et IO: RK809-5, rails discrets et en attente — circuits basés sur des sources, contraintes d''interface, limites PCB et validation.'
translation_key: rk3568-power-io-domain-hardware
slug: rk3568-power-io-domain-hardware
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- Sige3
tags:
- RK3568
- conception matérielle
- PCB
image: /assets/localized/figures/en/3ad031645b7713d9f24a.webp
excerpt: 'RK3568 domaines puissance et IO: RK809-5, rails discrets et en attente — circuits basés sur des sources, contraintes d''interface, limites PCB et validation.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3568 domaines puissance et IO: RK809-5, rails discrets et veille

Cette série réorganise le Guide de conception du matériel RK3568 V1.1 (chinois, 2021-06-08) et le Guide de conception des PCB à grande vitesse V1.0.0 (anglais, 2021-04-12) autour de questions d'ingénierie. ArmSoM [Sige3](https://www.armsom.org/sige3) utilise RK3568B2. Sa [documentation de tableau](https://docs.armsom.org/armsom-sige3) fournit une référence de produit pour étudier et évaluer ces sujets de conception. Les circuits de référence SoC ne décrivent pas tous les circuits Sige3 ni l'interface exposée. Confirmer les combinaisons SDK/BSP, noyau, révision de silicium, micrologiciel et périphérique. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**CN V1.1 §2.1.11; §2.2 · PDF 44-67**

## Aligner les rails et les logiciels physiques {#align-physical-rails-and-software}

PMUIO0 est fixé à 1.8V et PMUIO1 à 3.3V. PMUIO2 et VCCIO1–7 support 1.8V/3.3V, mais VCCIO2 est sélectionné par le matériel FLASH_VOL_SEL. Les réglages DTS pour d'autres domaines configurables doivent correspondre à des rails physiques. Les niveaux périphériques et les pull-ups doivent correspondre aussi. Avant de supprimer un domaine inutilisé, consultez également la table obligatoire de premier up; - non utilisé -) seul n'est pas suffisant.

## Le courant de crête n'est pas la puissance du système {#peak-current-is-not-system-power}

Les recommandations générales précisent un CPU BUCK évalué au moins 4A et des GPU/NPU/LOGIC BUCKs au moins 2A. Le découplage total du processeur dépasse 135μF; les sections générales du GPU/NPU/LOGIC précisent plus de 90μF. Connectez VDD_CPU_COM au chemin de rétroaction BUCK pour rendre compte de la chute des PCB. Page 67 liste les pics de module de référence: ne les additionnez pas en un pic SoC ou utilisez cette somme pour le refroidissement. Mesurer le démarrage, la charge constante, les DVFS et les transitoires de charge.

## Revoir le séquençage avec les systèmes de réserve {#review-sequencing-together-with-standby}

Pour le schéma discret, maintenir RESETn revendiqué pour au moins 10ms après le tassement final du rail; l'affirmer avant que les rails se désintègrent à l'arrêt. Le vélo rapide nécessite une analyse condensateur-décharge. PMIC_SLEEP est faible en fonctionnement, élevé en veille et faible à nouveau sur le sillage. Conserver les fournitures de DDR auto-réfrigérantes, PMU et les fournitures de réveil-IO nécessaires. La veille HID USB nécessite la commande USB PHY, de sorte que la table de maintien la plus profonde ne peut pas être appliquée aveuglément. Désactivez les nœuds DTS des modules non alimentés pour éviter les pendaisons d'initialisation.

## Garder les écarts de source visibles {#keep-source-discrepancies-visible}

La page 53 nécessite un BUCK LOGIQUE ≥2A, alors que le schéma discret à la page 66 dit ≥1.5A. L'onduleur général en échelon de charge est de ±3%, contre ±5% dans la section discrète; le découplage LOGIC est également indiqué comme étant >90μF et >99μF. Cet article ne fusionne pas silencieusement ces spécifications. Résolvez-les contre les modèles transitoires errata, de référence et de régulateur actuels, puis validez les PCB, la température et la charge réelle.

## Tableau complet des pics de source {#complete-source-peak-current-table}

Tableau 2–14, page 67. Les cas à déterminer ne sont pas précisés. Ne additionnez pas ces valeurs comme puissance SoC.

| Nom de puissance | V | mA |
| --- | --- | --- |
| PMUPLL_AVDD_0V9 | 0.9 | 10 |
| PMUPLL_AVDD_1V8 | 1.8 | 9 |
| SYSPLL_AVDD_0V9 | 0.9 | 30 |
| SYSPLL_AVDD_1V8 | 1.8 | 18 |
| PMU_VDD_LOGIC_0V9 | 0.9 | 50 |
| VDD_CPU | DVFS | 3000 |
| VDD_GPU | DVFS | 1200 |
| VDD_NPU | DVFS | 1000 |
| VDD_LOGIC | 0.9 | 1200 |
| DDRPHY_VDDQ | 1.1/1.2/1.35/1.5 | TBD |
| DDRPHY_VDDQL | 0.6/1.1/1.2/1.35/1.5 | TBD |
| USB3_AVDD_0V9 | 0.9 | 5 |
| USB3_AVDD_1V8 | 1.8 | 30 |
| USB3_AVDD_3V3 | 3.3 | 10 |
| USB2_AVDD_0V9 | 0.9 | 5 |
| USB2_AVDD_1V8 | 1.8 | 30 |
| USB2_AVDD_3V3 | 3.3 | 10 |
| MULTI_PHY_AVDD_0V9 | 0.9 | 150 |
| MULTI_PHY_AVDD_1V8 | 1.8 | 21 |
| PCIE30_AVDD_0V9 | 0.9 | 160 |
| PCIE30_AVDD_1V8 | 1.8 | 60 |
| MIPI_CSI_RX_AVDD_0V9 | 0.9 | 10 |
| MIPI_CSI_RX_AVDD_1V8 | 1.8 | 2.5 |
| MIPI_DSI_TX0/LVDS_TX0_AVDD_0V9 | 0.9 | 50 |
| MIPI_DSI_TX0/LVDS_TX0_AVDD_1V8 | 1.8 | 15 |
| MIPI_DSI_TX1_AVDD_0V9 | 0.9 | 50 |
| MIPI_DSI_TX1_AVDD_1V8 | 1.8 | 15 |
| eDP_TX_AVDD_0V9 | 0.9 | 150 |
| eDP_TX_AVDD_1V8 | 1.8 | 100 |
| HDMI_TX_AVDD_0V9 | 0.9 | 25 |
| HDMI_TX_AVDD_1V8 | 1.8 | 16 |
| SARADC_AVDD_1V8 | 1.8 | 1.5 |
| OTP_VCC18 | 1.8 | 59 |
| PMUIO0 | 1.8 | TBD |
| PMUIO1 | 3.3 | TBD |
| PMUIO2/VCCIO1/2/3/4/5/6/7/ | 1.8/3.3 | TBD |


## Paramètres et contraintes de la source {#source-parameters-and-constraints}

| Article | Référence des sources |
| --- | --- |
| VDD_CPU | BOUCHE ≥4A; C >135μF |
| VDD_GPU / VDD_NPU | BOUCHE ≥2A; C >90μF |
| VDD_LOGIC | p53 ≥2A / p66 ≥1.5A |
| RESETN | ≥10ms après stabilisation du rail final |
| PMIC_SLEEP | RUN=0; SLEEP=1 |

Exemple de source DTS pour VCCIO4 à moteur physique à 3.3V. Sa référence d'approvisionnement doit correspondre. Ne pas coller sur une autre configuration de tableau.

```dts
&pmu_io_domains {
    status = "okay";
    pmuio2-supply = <&vcc_3v3>;
    vccio1-supply = <&vcc_3v3>;
    vccio3-supply = <&vcc_3v3>;
    vccio4-supply = <&vcc_3v3>;
    vccio5-supply = <&vcc_3v3>;
    vccio6-supply = <&vcc_3v3>;
    vccio7-supply = <&vcc_3v3>;
};
```

## Chiffres des sources {#source-figures}

Les captures d'écran de la page source conservent les étiquettes et le contexte des circuits; les tableaux de texte et de paramètres des articles restent modifiables. Aucune édition en anglais du guide principal chinois n'a été fournie, de sorte que ses chiffres restent en chinois dans les quatre langues. Les images du guide des PCB anglais sont étiquetées en conséquence. Les références de page sont des pages PDF physiques.

[![RK3568 domaines puissance et IO: RK809-5, rails discrets et veille — Guide matériel chinois, PDF 63](/assets/localized/figures/en/3ad031645b7713d9f24a.webp)](/assets/localized/figures/en/3ad031645b7713d9f24a.webp)

Guide du matériel chinois · PDF 63

[![RK3568 domaines puissance et IO: RK809-5, rails discrets et veille — Guide matériel chinois, PDF 65](/assets/localized/figures/en/3931ac2d2fa776ffb863.webp)](/assets/localized/figures/en/3931ac2d2fa776ffb863.webp)

Guide matériel chinois · PDF 65

## Autres ressources de lecture et de développement {#further-reading-and-development-resources}

- [RK3568 conception matérielle: 10 circuits, PCB et sujets de production](/fr/articles/rk3568-hardware-design-series/)
- [Système minimal RK3568 : horloges, réinitialisation, démarrage et débogage](/fr/articles/rk3568-boot-clock-reset-hardware/)
- [RK3568 conception DDR: dispositifs, topologie, contraintes de CCE et de routage](/fr/articles/rk3568-ddr-topology-routing/)
- [ArmSoM Docs](https://docs.armsom.org/)
- [ArmSoM](https://www.armsom.org/)
