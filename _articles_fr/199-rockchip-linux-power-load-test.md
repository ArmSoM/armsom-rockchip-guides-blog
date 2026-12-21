---
title: Test de charge de puissance de Rockchip Linux et optimisation
description: Essai de charge d'énergie de la puce de roche Linux et optimisation — RK3399, Buildroot / Debian 9, RK-SM-YF-385 V1.0.1
excerpt: Test de charge de puissance de Rockchip Linux et optimisation
translation_key: 199-rockchip-linux-power-load-test
slug: 199-rockchip-linux-power-load-test
lang: fr
date: '2026-10-26'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- RK3399
- Linux
- Puissance
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Test de charge de puissance de Rockchip Linux et optimisation

Référence de la plateforme ArmSoM. Source RK-SM-YF-385 V1.0.1 décrit les tests de puissance, le diagnostic initial et l'optimisation pour RK3399 avec Buildroot / Debian 9, visant à équilibrer les performances du système, une consommation d'énergie raisonnable et la sécurité. Aucun noyau, aucune version SDK/BSP exacte ou ArmSoM n'est spécifié. Vérifiez le schéma de carte, l'alimentation, l'affichage, les pilotes et SDK avant d'utiliser. Les mesures ci-dessous sont des exemples de fabricants, et non des tests ArmSoM; aucune validation matérielle n'a été effectuée.

Seule la source chinoise est disponible. Les trois chiffres utilisent des originaux chinois, et non des prétendus chiffres anglais. Les deux tables raster sont également restaurées comme des tables modifiables. Tableau de soutien des sources :

| Puce | Construire la racine | Debian 9 |
| --- | --- | --- |
| RK3399 | Y | Y |

## 1. Consommation d'énergie par scénario de système {#1-power-consumption-by-system-scenario}

Conditions d'essai RK3399: CPU 4xA53+2xA72 jusqu'à 1.8GHz; DDR jusqu'à 856MHz; GPU jusqu'à 800MHz. Ce qui suit couvre le bureau statique, la lecture vidéo, les tests de stress et le sommeil profond sous Buildroot / Debian 9 Linux.

### 1.1 Mesures des scénarios de construction {#11-buildroot-scenario-measurements}

![Tableau de mesure des sources de buildroot (original chinois)](/docs/rockchip-linux-power-load-test/assets/cn-p4-1.webp)

Tableau de mesure des sources de buildroot (original chinois)

`RK_IND_EVB_RK3399_LP4D200P232SD8_V11_20190905` · `Sample:41810` · `693 Sample/S` · `00:01:00`

| Scénario d'essai | VCC_SOC (mW) | VCC12V_DCIN (V) | VCC12V_DCIN (mA) | VDD_CPU_B (V) | VDD_CPU_B (mA) | VDD_GPU (V) | VDD_GPU (mA) | VDD_LOG (V) | VDD_LOG (mA) | VDD_CENTER (V) | VDD_CENTER (mA) | VDD_CPU_L (V) | VDD_CPU_L (mA) | VCC_DDR (V) | VCC_DDR (mA) | VCC3V3_SYS (V) | VCC3V3_SYS (mA) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Bureau statique (affichage en annexe) | 1982.4726 | 11.932 | 907.6 | 0.856 | 16.5 | 0.862 | 60.5 | 0.96 | 276 | 0.924 | 531.7 | 0.832 | 18.5 | 1.088 | 58.1 | 3.26 | 331.7 |
| Bureau statique (affichage supprimé) | 1876.9895 | 12.02 | 708.9 | 0.853 | 14.8 | 0.86 | 57.5 | 0.963 | 227.6 | 0.921 | 496.8 | 0.829 | 10.2 | 1.091 | 57.2 | 3.259 | 327.5 |
| 1080p Transformateurs 3 | 2340.035 | 11.89 | 997.5 | 0.857 | 20.7 | 0.862 | 187.4 | 0.959 | 297.1 | 0.929 | 739.1 | 0.841 | 54.3 | 1.08 | 58.8 | 3.261 | 331.2 |
| Oiseaux | 2392.5669 | 11.881 | 1019.6 | 0.858 | 20.5 | 0.863 | 137.6 | 0.959 | 304.9 | 0.932 | 815.8 | 0.845 | 68.4 | 1.078 | 58.8 | 3.26 | 332 |
| Essai Glmark2 | 2410.0431 | 11.887 | 1007.9 | 0.860 | 67.3 | 0.887 | 225.4 | 0.953 | 351 | 0.926 | 593.7 | 0.834 | 47.8 | 1.08 | 58.4 | 3.257 | 357.7 |
| Essai de résistance | 4126.4532 | 11.736 | 1340 | 0.912 | 764.9 | 1.081 | 191.1 | 0.948 | 438.4 | 0.935 | 818.7 | 1.125 | 763.1 | 1.063 | 60.7 | 3.26 | 336.1 |
| Essai de sommeil profond | 120.5585 | 12.325 | 22.1 | 0 | 0 | 0 | 0 | 0.979 | 35.1 | 0 | 0 | 0 | 0 | 1.093 | 53.6 | 3.287 | 8.4 |

L'analyse de la source donne les valeurs suivantes (arrondi original retenu; non recalculé à partir du tableau):

| Scénario | Symbole | Puissance |
| --- | --- | --- |
| Affichage | Pd | 2.3W |
| Total des bureaux statiques | Pui | 10.8W |
| 1080P total vidéo | Ρ | 11.86W |
| 4K@30fps total vidéo | Pb | 12.1W |
| Total des dépenses | Pg | 11.98W |
| Total des essais de résistance | Ps | 15.72W |
| Sièges de bureau statiques SoC | Psui | 1.88W |
| 1080P vidéo SoC | Psl | 2.34W |
| Vidéo 4K SoC | Psb | 2.39W |
| Glmark2 SoC | Psg | 2.41W |
| Test de stress SoC | Pss | 4.13W |
| SoC profond | Ps2 | 120.5mW |

### 1.2 Mesures des scénarios Debian 9 {#12-debian-9-scenario-measurements}

![Tableau de mesure des sources de Debian 9 (original chinois)](/docs/rockchip-linux-power-load-test/assets/cn-p4-2.webp)

Tableau de mesure des sources de Debian 9 (original chinois)

`RK_IND_EVB_RK3399_LP4D200P232SD8_V11_20190905` · `Sample:41810` · `693 Sample/S` · `00:01:00`

| Scénario d'essai | VCC_SOC (mW) | VCC12V_DCIN (V) | VCC12V_DCIN (mA) | VDD_CPU_B (V) | VDD_CPU_B (mA) | VDD_GPU (V) | VDD_GPU (mA) | VDD_LOG (V) | VDD_LOG (mA) | VDD_CENTER (V) | VDD_CENTER (mA) | VDD_CPU_L (V) | VDD_CPU_L (mA) | VCC_DDR (V) | VCC_DDR (mA) | VCC3V3_SYS (V) | VCC3V3_SYS (mA) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Bureau statique (affichage en annexe) | 1966.9842 | 11.927 | 909.3 | 0.856 | 15 | 0.866 | 52.3 | 0.961 | 270.7 | 0.924 | 525.7 | 0.833 | 14 | 1.088 | 59.2 | 3.261 | 333.3 |
| Bureau statique (affichage supprimé) | 1894.8035 | 12.021 | 700.9 | 0.853 | 17 | 0.863 | 55.6 | 0.963 | 228.7 | 0.921 | 499.8 | 0.83 | 15.1 | 1.09 | 57.9 | 3.259 | 330.2 |
| 1080p Transformateurs 3 | 2231.3292 | 11.907 | 959.9 | 0.857 | 18.3 | 0.864 | 61.1 | 0.952 | 356.5 | 0.927 | 701.5 | 0.832 | 25.6 | 1.085 | 58.4 | 3.26 | 333.9 |
| Oiseaux | 2381.1659 | 11.887 | 1006.8 | 0.857 | 25.8 | 0.864 | 66 | 0.951 | 366.7 | 0.931 | 815.8 | 0.836 | 32.7 | 1.078 | 58.4 | 3.259 | 338.6 |
| Essai Glmark2 | 2342.1851 | 11.887 | 1006.8 | 0.866 | 84.7 | 0.954 | 231 | 0.953 | 351.2 | 0.926 | 591.4 | 0.833 | 19.6 | 1.083 | 58.7 | 3.26 | 333.2 |
| Essai de résistance | 4057.176 | 11.729 | 1360 | 1.01 | 805.7 | 0.867 | 147.5 | 0.948 | 445.5 | 0.938 | 814.4 | 1.123 | 683.5 | 1.057 | 60 | 3.261 | 336.8 |
| Essai de sommeil profond | 111.6261 | 12.325 | 20.9 | 0 | 0 | 0 | 0 | 0.979 | 32.3 | 0 | 0 | 0 | 0 | 1.094 | 53.3 | 3.287 | 6.6 |

L'analyse de la source donne les valeurs suivantes (arrondi original retenu; non recalculé à partir du tableau):

| Scénario | Symbole | Puissance |
| --- | --- | --- |
| Affichage | Pd | 2.4W |
| Total des bureaux statiques | Pui | 10.84W |
| 1080P total vidéo | Ρ | 11.43W |
| 4K@30fps total vidéo | Pb | 11.96W |
| Total des dépenses | Pg | 11.97W |
| Total des essais de résistance | Ps | 15.95W |
| Sièges de bureau statiques SoC | Psui | 1.89W |
| 1080P vidéo SoC | Psl | 2.23W |
| Vidéo 4K SoC | Psb | 2.38W |
| Glmark2 SoC | Psg | 2.34W |
| Test de stress SoC | Pss | 4.06W |
| SoC profond | Ps2 | 111.6mW |

## 2. Optimisation de la puissance du système {#2-system-power-optimization}

### 2.1 Étapes de diagnostic initiales {#21-initial-diagnostic-steps}

#### 2.1.1 Comparer la puissance totale {#211-compare-total-power}

Premièrement, comparez la puissance totale pour le même scénario afin d'évaluer si la consommation des cartes est normale, en utilisant les données précédentes comme référence. Si le tableau de clients diffère sensiblement du tableau de Rockchip SDK, décomposez la consommation plus loin. En dehors des différences matérielles, gardez les conditions de test identiques : par exemple, utilisez la même source vidéo 1080P/4K et supprimez l'écran eDP et l'écran HDMI.

#### 2.1.2 Décompression de la puissance par rail {#212-break-down-power-by-rail}

Comprendre l'arbre de puissance du projet. La figure montre la carte d'excavateur RK3399. Dériver l'arbre du schéma, insérer une résistance série dans chaque circuit pertinent (la source recommande généralement 20mR), et mesurer le courant. La source sépare VCC3V3_SYS, VDD_CPU_B, VDD_CPU_L, VDD_GPU, VDD_LOG, VDD_0V9, VDD_CENTER, VCC_DDR et VCC_1V8. D'abord, comparez la consommation de gros/petits processeurs, de GPU et de DDR et l'échelle de fréquence. Si la tension est relevée, vérifiez si l'accroissement est un multiple entier de 12,5mv. Lorsque la politique de mise à l'échelle est normale, comparez d'autres périphériques.

![RK3399 Arbre de puissance de l'excavateur (source chinoise)](/docs/rockchip-linux-power-load-test/assets/cn-p5-1.webp)

RK3399 Arbre de puissance de l'excavateur (source chinoise)

#### 2.1.3 Horloges de contrôle {#213-check-clocks}

Inspecter la fréquence d'horloge du sous-système, enable_count, prepare_count et les relations parent/enfant. Les exemples de saradc ci-dessous conservent les commentaires de la source :

```text
# 获取总的Clock状态：
cat /sys/kernel/debug//clk/clk_summary
# 设置频率（单位 HZ）：
echo 24000000 > /sys/kernel/debug/clk_saradc/clk_rate
# 获取频率：
cat /sys/kernel/debug/clk_saradc/clk_rate
# 打开 clock：
echo 1 > /sys/kernel/debug/clk_saradc/clk_enable_count
# 关闭 clock：
echo 0 > /sys/kernel/debug/clk_saradc/clk_enable_count
```

enable_count augmente de 1 lorsqu'un pilote permet explicitement une horloge avec clk_enable. Certaines horloges par défaut toujours sur l'écran peuvent afficher soit 1 ou 0 et n'ont pas besoin d'être le focus principal. Vérifiez si les appareils inutilisés ont CLK enable_cnt=0; sinon, la source suggère de désactiver manuellement l'horloge pour le diagnostic. Assurez-vous que le matériel actif ne sera pas affecté.

#### 2.1.4 Domaines de contrôle de la puissance (PD) {#214-check-power-domains-pd}

Vérifiez chaque état de police. Les modules inutilisés doivent être suspendus; un PD ne s'éteint qu'après que tous ses appareils ont été suspendus. La sortie originale continue à travers la limite de page ci-dessous :

```text
# cat /sys/kernel/debug/pm_genpd/pm_genpd_summary
domain status slaves
/device runtime status
----------------------------------------------------------------------
pd_vopl on
/devices/platform/ff8f3f00.iommu active
/devices/platform/ff8f0000.vop active
pd_vopb off
/devices/platform/ff903f00.iommu suspended
/devices/platform/ff900000.vop suspended
pd_vo on pd_vopb, pd_vopl
pd_tcpc1 on
/devices/platform/ff800000.phy active
pd_tcpc0 on
/devices/platform/ff7c0000.phy active
pd_isp1 on
/devices/platform/ff924000.iommu active
/devices/platform/ff920000.rkisp1 suspended
pd_isp0 on
/devices/platform/ff914000.iommu active
/devices/platform/ff910000.rkisp1 suspended
pd_hdcp on
/devices/platform/ff940000.hdmi active
```

Configuration DTS, en utilisant vopb:

```text
vopb: vop@ff900000 {
    power-domains = <&power RK3399_PD_VOPB>;
};
```

Sans référence PD dans le nœud DTS, le framework considère le domaine inutilisé et le désactive après démarrage. Avec une référence PD mais pas d'opérations d'exécution dans le pilote vop, le périphérique devient non supporté et le PD reste allumé. Avec les opérations de référence et de conduite, le pilote contrôle si la PD est activée. Pour réduire la consommation d'autonomie, inspecter le résumé PD et l'arborescence des horloges et éteindre les modules inutilisés.

### 2.2 Étapes initiales d ' optimisation {#22-initial-optimization-steps}

#### 2.2.1 Modifier la luminosité du rétroéclairage par défaut {#221-change-default-backlight-brightness}

```text
[root@rk3399:/]# cat /sys/class/backlight/backlight/brightness
200
```

La plage par défaut est 0–255; les valeurs plus grandes sont plus claires. Réglez 100 initialement et réduisez encore plus comme l'application le permet.

```text
echo 100 > /sys/class/backlight/backlight/brightness
```

#### 2.2.2 Réduire le taux de rafraîchissement {#222-reduce-refresh-rate}

Si le taux réel de l'image GPU reste inférieur à 30fps dans le scénario prévu, ajuster le taux de rafraîchissement DSI. C'est la source de diff partielle; la source omet la fin du noeud, donc ce n'est pas un DTS complet autonome.

```text
native-mode= <&mipi_1280x800>;
mipi_1280x800: mipi-1280x800 {
-clock-frequency = <76000000>;
+ clock-frequency = <60000000>;//45fps
hactive = <800>;
vactive = <1280>;
hsync-len = <10>;
```

#### 2.2.3 Désactiver le FSI {#223-disable-the-isp}

Désactiver les modules inutilisés dans DTS. Pour une caméra USB, la source suggère de désactiver ISP :

```text
+&isp0{
+    status = "disabled";
+};
+
+&isp1 {
+    status = "disabled";
+};
+
+&isp0_mmu {
+    status = "disabled";
+};
+
+&isp1_mmu {
+    status = "disabled";
+};
```

#### 2.2.4 Modifier la politique d'échelle de fréquence {#224-change-the-frequency-scaling-policy}

```text
--- a/arch/arm64/boot/dts/rockchip/rk3399-opp.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3399-opp.dtsi
@@ -50,6 +50,8 @@
rockchip,temp-hysteresis = <5000>;
rockchip,low-temp = <10000>;
rockchip,low-temp-min-volt = <900000>;
+ rockchip,high-temp = <45000>;
+ rockchip,high-temp-max-volt = <1000000>;
nvmem-cells = <&cpul_leakage>, <&specification_serial_number>;
nvmem-cell-names = "cpu_leakage",
@@ -141,6 +143,8 @@
rockchip,temp-hysteresis = <5000>;
rockchip,low-temp = <10000>;
rockchip,low-temp-min-volt = <900000>;
+ rockchip,high-temp = <45000>;
+ rockchip,high-temp-max-volt = <1025000>;
nvmem-cells = <&cpub_leakage>, <&specification_serial_number>;
nvmem-cell-names = "cpu_leakage",
```

#### 2.2.5 Régler la charge cible {#225-adjust-target-load}

La charge par défaut est 90. Seule la ligne de rupture PDF dans la commande chat a été jointe :

```text
[root@rk3399:/sys/devices/system/cpu/cpufreq/policy4/interactive]# cat target_loads
90
```

La source propose les valeurs suivantes. Son exemple affiche toujours la sortie du chat et ne donne aucune commande d'écriture; ne pas erreur cat pour une opération de réglage:

```text
[root@rk3399:/sys/devices/system/cpu/cpufreq/policy4/interactive]# cat target_loads
65 1008000:70 1200000:75 1416000:80 1608000:90
```

## Notes d ' édition et d ' adaptation {#editorial-and-adaptation-notes}

Les orthographes sources `20mR` et `12.5mv` sont conservés; elles désignent normalement les milliohms et les millivolts, mais vérifiez le schéma et le CMI. La barre oblique doublée dans `/sys/kernel/debug//clk/clk_summary` et les chemins `clk_saradc` originaux sont conservés; vérifier par rapport aux débogueurs du noyau réels. La puissance SoC, la puissance d'entrée de la carte et les conditions d'affichage-enlèvement sont distinctes; ne les mélangez pas. Les arrondis n'ont pas été réécrits à partir des valeurs de la table. Section 2.2.4 Les paramètres de température/tension ne sont pas des valeurs universellement sûres pour chaque SDK.

Références officielles: [Rockchip](https://www.rock-chips.com/); [Document ArmSoM](https://docs.armsom.org/).

{% endraw %}
