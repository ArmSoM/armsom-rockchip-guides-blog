---
title: 'RK3399 PCIe Developer Guide: DTS, NVMe, ASPM et dépannage'
description: 'RK3399 PCIe Developer Guide: DTS, NVMe, ASPM et dépannage — RK-KF-YF-175 V1.1.0; Linux 4.4/4.19'
translation_key: 113-rockchip-rk3399-pcie
slug: 113-rockchip-rk3399-pcie
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- RK3399
- PCIe
- NVMe
excerpt: 'RK3399 PCIe Developer Guide: DTS, NVMe, ASPM et dépannage — RK-KF-YF-175 V1.1.0; Linux 4.4/4.19'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RK3399 PCIe Developer Guide: DTS, NVMe, ASPM et dépannage

Traduction technique complète de chinois RK-KF-YF-175 V1.1.0, pages 4–8. La source s'applique à RK3399 et aux noyaux 4.4/4.19. Il s'agit d'une référence de plate-forme; aucune carte ArmSoM correspondante n'est confirmée et le support n'est pas étendu à tous les panneaux ArmSoM ou autres SoCs. Vérifiez les véritables SDK/BSP, PCIe pins, puissance, arbre de périphérique et pilotes périphériques pour la carte. Seul le PDF chinois est disponible; les quatre langues utilisent ses chiffres. Les résultats du tableau sont des exemples de fournisseurs RK3399 EVB3, et non des mesures ArmSoM. Aucune validation matérielle n'a été effectuée.

> Problèmes de source conservés : la notation DTS `status = <okay>;` et la référence d'approvisionnement `vpcie0v9-supply = <&vdd_pcie1v8>;` doivent être vérifiées par rapport au BSP/schematic réel, non copiées aveuglément. Les déclarations d'échange de voies, de puissance et de bande passante sont des allégations de source; le fournisseur n'a pas explicitement testé l'échange de voies. Le test d'écriture de fio ci-dessous écrase le périphérique de bloc cible ; ne l'exécutez pas sur un périphérique contenant des données. Les suggestions d'augmentation de tension ultérieure ne sont pas des instructions de fonctionnement sûres; ne jamais dépasser les spécifications de la carte/composante.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerne Linux Rockchip](https://github.com/rockchip-linux/kernel)

## 1. Configuration DTS {#1-dts-configuration}

1. `ep-gpios = <&gpio3 13 GPIO_ACTIVE_HIGH>;` configure le signal de réinitialisation PCIe PERST#. Que l'appareil soit branché dans une fente ou soudé vers le bas, localisez cette broche dans le schéma et configurez-la correctement; sinon, l'établissement de liens échouera.

2. `num-lanes = <4>;` définit le nombre de voies utilisées par le périphérique PCIe. Normalement aucun ajustement n'est nécessaire : le logiciel détecte et désactive les voies inutilisées pour économiser de l'énergie.

3. `status = <okay>;` est la notation exacte dans la source. Activez `pcie0` et `pcie_phy`. Ils sont désactivés par défaut parce que la détection PCIe ajoute un retard de démarrage important quand aucun périphérique n'est attaché. Les projets nécessitant PCIe doivent les activer. Consultez la note éditoriale sur la syntaxe source avant de l'utiliser.

4. `vpcie3v3-supply = <&vdd_pcie3v3>;` est optionnel et configure l'alimentation 3V3 du périphérique. Si la carte doit contrôler le signal d'activation de l'alimentation, définissez le régulateur correspondant comme dans l'exemple. Pour la configuration du régulateur, consultez `Documentation/devicetree/bindings/regulator/`.

5. `vpcie1v8-supply = <&vdd_pcie1v8>;` — voir point 4.

6. `vpcie0v9-supply = <&vdd_pcie1v8>;` — voir l'article 4. Cette valeur de source est conservée, non confirmée comme la bonne alimentation en carte.

## 2. configuration de menuconfig {#2-menuconfig-configuration}

1. Activer les options suivantes pour la fonctionnalité PCIe :

```text
CONFIG_PCI=y
CONFIG_PCI_DOMAINS=y
CONFIG_PCI_DOMAINS_GENERIC=y
CONFIG_PCI_SYSCALL=y
CONFIG_PCI_BUS_ADDR_T_64BIT=y
CONFIG_PCI_MSI=y
CONFIG_PCI_MSI_IRQ_DOMAIN=y
CONFIG_PHY_ROCKCHIP_PCIE=y
CONFIG_PCIE_ROCKCHIP=y
CONFIG_PCIEPORTBUS=y
CONFIG_PCIEASPM=y
CONFIG_PCIEASPM_POWERSAVE=y
CONFIG_PCIE_PME=y
CONFIG_GENERIC_MSI_IRQ=y
CONFIG_GENERIC_MSI_IRQ_DOMAIN=y
CONFIG_IRQ_DOMAIN=y
CONFIG_IRQ_DOMAIN_HIERARCHY=y
```

2. Activer les périphériques NVMe (SSD connectés au PCIe) :

```text
CONFIG_BLK_DEV_NVME=y
```

3. Activer les appareils AHCI (SSD de SATA derrière un adaptateur PCIe-to-SATA):

```text
CONFIG_SATA_PMP=y
CONFIG_SATA_AHCI=y
CONFIG_SATA_AHCI_PLATFORM=y
CONFIG_ATA_SFF=y
CONFIG_ATA=y
```

Note : le noyau open-source 4.4 par défaut ne prend en charge que les périphériques énumérés dans `drivers/ata/ahci.c`. Pour d'autres périphériques, contactez le fabricant ou le distributeur de l'appareil.

4. Pour la configuration de PCIe Wi-Fi, consultez la documentation du fournisseur de Wi-Fi.

## 3. Configuration de ligne de commande du noyau {#3-kernel-command-line-configuration}

Pour plus de détails, consultez `Documentation/kernel-parameters.txt` dans le noyau. Seuls quelques paramètres importants sont décrits ici.

1. `nomsi`: ajouter `pci=nomsi` au paramètre pour utiliser les interruptions Legacy.

2. `pcie_bus_safe`: la source indique que le réglage de `pci=pcie_bus_safe` ajuste la taille maximale de charge utile (MPS) à travers la hiérarchie PCIe à son maximum et peut améliorer la bande passante. Cette description est conservée comme une revendication source; vérifiez l'implémentation du noyau et les limites du périphérique.

3. `pcie_aspm`: définissez `pcie_aspm=off` pour désactiver la gestion de l'alimentation dynamique des liens pour les tests. Sinon, la configuration par défaut suit la négociation matérielle.

## 4. Questions fréquemment posées {#4-frequently-asked-application-questions}

### Q1 : Peut-on changer de voie pour simplifier le routage des BPC? {#q1-can-lanes-be-interchanged-to-simplify-pcb-routing}

R1 : La source dit que c'est théoriquement possible : les voies RC [1–4] peuvent correspondre arbitrairement à des voies EP/switch [1–4], sans changement de logiciel. **Le fournisseur indique explicitement que cela n'a pas été vérifié en réalité; évaluez avec prudence.**

### Q2 : La polarité différentielle dans une voie peut-elle être échangée? {#q2-can-the-differential-polarity-within-one-lane-be-interchanged}

Par exemple, RC lie1 RX+ à EP/switch RX-, TX+ à TX- ou d'autres combinaisons de polarité RX/TX ?

A2: La source permet ces combinaisons sans manipulation supplémentaire de logiciel; la machine d'état de détection PCIe les comptabilise.

### Q3 : Les quatre voies de RK3399 peuvent-elles être divisées en 1-1-1-1, 2-2 ou une autre combinaison? {#q3-can-rk3399s-four-lanes-be-split-into-1-1-1-1-2-2-or-another-combination}

A3: RK3399 dispose d'un RC et ne supporte pas cette bifurcation. Utilisez un commutateur PCIe pour plusieurs appareils. Le fournisseur a déclaré tester un commutateur Pericom et l'a décrit comme probablement l'option la moins chère à ce moment-là; c'est un énoncé de source historique, pas une recommandation de prix actuelle.

### Q4 : RK3399 supporte-t-il les SSD ? {#q4-does-rk3399-support-ssds}

A4: La source distingue les SSD NVMe, utilisant PCIe à l'interface physique, des SSD mSATA, en utilisant SATA. Pour ces derniers, utilisez un adaptateur PCIe-to-SATA ou USB-to-SATA.

### Q5: Quelle est la capacité maximale de NVMe, et peut-il être un lecteur de démarrage? {#q5-what-is-the-maximum-nvme-capacity-and-can-it-be-a-boot-drive}

A5: La source attribue la limite de capacité au système de fichiers plutôt qu'au pilote. RK3399 peut démarrer le support de démarrage NVMe depuis U-Boot, nécessitant un SPI-NOR supplémentaire pour tenir miniloader car MaskROM n'a pas de pilote NVMe ou PCIe.

### Q6 : Quelle bande passante est atteinte avec un appareil NVMe, et comment est-il testé ? {#q6-what-bandwidth-is-achieved-with-an-nvme-device-and-how-is-it-tested}

A6: Le fournisseur a utilisé fio. Construisez votre propre fio avec libaio statiquement lié. Les résultats de commande et de fournisseur d'origine suivent; ce ne sont pas des mesures ArmSoM.

```sh
./fio -filename=/dev/block/nvme0n1 -direct=1 -iodepth 4 -thread=1 -rw=write -ioengine=libaio -bs=1M -size=200G -numjobs=30 -runtime=60 -group_reporting -name=my
```

![Tableau d'essai du fournisseur (original chinois)](/docs/rockchip-rk3399-pcie/assets/cn-p006-figure-01.webp)

FIO · RK3399 EVB3 · PCIe1.0×4 · Charge utile:256 · SSD: Samsung SM961 MZVPW256HEGL

| Essai | ioprofondeur | fil | iomoteur | performances | IOPS AVG |
| --- | --- | --- | --- | --- | --- |
| 1M séquentielle lire | 4 | 1 | libaio | 784032KB/s |  |
| 1M écriture séquentielle | 4 | 1 | libaio | 792945KB/s |  |
| 4K écriture aléatoire | 64 | 6 | libaio |  | 194343 |
| 8K écriture aléatoire | 64 | 6 | libaio |  | 98200 |
| Écrire au hasard 16K | 64 | 6 | libaio |  | 49159 |
| 4K au hasard lire | 64 | 6 | libaio |  | 170677 |
| 8K lire au hasard | 64 | 6 | libaio |  | 93934 |
| 16K au hasard lire | 64 | 6 | libaio |  | 44893 |

![Tableau d'essai du fournisseur (original chinois)](/docs/rockchip-rk3399-pcie/assets/cn-p006-figure-02.webp)

FIO · RK3399 EVB3 · PCIe2.0×4 · Charge utile:256 · SSD: Samsung SM961 MZVPW256HEGL

| Essai | ioprofondeur | fil | iomoteur | performances | IOPS AVG |
| --- | --- | --- | --- | --- | --- |
| 1M séquentielle lire | 4 | 1 | libaio | 1452.2MB/s |  |
| 1M écriture séquentielle | 4 | 1 | libaio | 1039.1MB/s |  |
| 4K écriture aléatoire | 64 | 6 | libaio |  | 208538 |
| 8K écriture aléatoire | 64 | 6 | libaio |  | 105924 |
| Écrire au hasard 16K | 64 | 6 | libaio |  | 47737 |
| 4K au hasard lire | 64 | 6 | libaio |  | 246223 |
| 8K lire au hasard | 64 | 6 | libaio |  | 174749 |
| 16K au hasard lire | 64 | 6 | libaio |  | 80787 |

### Q7: RK3399 supporte-t-il un GPU discret? {#q7-does-rk3399-support-a-discrete-gpu}

R7: Théoriquement oui si un pilote ARM est disponible, mais la source dit que ce n'est pas pratique: seulement 32M d'espace physique d'adresse de bus PCIe est disponible pour les BAR, moins que les GPU discrets nécessitent normalement. Un commutateur ne résout pas cela; il a besoin d'espace d'adresse lui-même et augmente les besoins d'espace d'adresse du RC.

### Q8: Quelles alimentations les appareils PCIe utilisent-ils? {#q8-which-power-supplies-do-pcie-devices-use}

A8: La source énumère 0.9V, 3V3, 3V3_AUX et 12V. Elle associe 0.9V principalement avec PCIe Wi-Fi, et 3V3 avec la plupart des appareils. L'assistant 3V3_AUX doit rester alimenté pendant la suspension lorsqu'un appareil doit continuer à fonctionner, par exemple Wi-Fi réveillant l'hôte. 12V est utilisé par des appareils de puissance supérieure tels que les commutateurs et les GPU. Suivez les exigences du fabricant d'EP/switch.

### Q9: Comment l'ASPM peut-il être contrôlé sur RK3399? {#q9-how-can-aspm-be-controlled-on-rk3399}

A9: Cinq méthodes sont données:

1. Ajouter `pcie_aspm=off` à la ligne de commande du noyau.
2. Configurez `link_state` sur la console; cela nécessite `CONFIG_PCIEASPM_DEBUG=y`:

```text
# cat /sys/bus/pci/devices/0000:00:00.0/power/link_state
7
# echo 0 > /sys/bus/pci/devices/0000:00:00.0/power/link_state
```

3. Désactiver `CONFIG_PCIEASPM`.
4. Utilisez `setpci`, par exemple `setpci -s 0:0 0xd0.w=0xC00`. Connaître d'abord le BDF du périphérique cible.
5. Exécutez `echo performance > /sys/module/pcie_aspm/parameters/policy` sur la console.

### Q10: Comment les informations PCIe peuvent-elles être inspectées sur RK3399? {#q10-how-can-pcie-device-information-be-inspected-on-rk3399}

A10: La question originale épele la puce `RK399`. Copiez `lspci` sur l'appareil et accordez l'autorisation d'exécution. Les commandes communes sont `lspci -vvv` pour les propriétés et l'état d'exploitation et `lspci -t` pour l'arborescence topologique PCIe. Voir `lspci --help` pour d'autres paramètres.

### Q11: Comment les registres PCIe peuvent-ils être modifiés à partir de l'espace utilisateur? {#q11-how-can-pcie-registers-be-modified-from-user-space}

A11: Utiliser `setpci` seulement après avoir obtenu la cible BDF avec `lspci` et comprendre les décalages de registre pertinents dans le protocole. Consultez `setpci --help`. La source appelle cela un outil avancé et conseille contre son utilisation sans connaissance adéquate du protocole PCIe.

## 5. Dépannage {#5-troubleshooting}

### 5.1 Échec de l'entraînement {#51-link-training-failure}

```text
rockchip-pcie f8000000.pcie: PCIe link training gen1 timeout!
rockchip-pcie: probe of f8000000.pcie failed with error -1
```

La source attribue un échec de formation au fait que le périphérique n'est pas opérationnel. Vérifiez d'abord `ep-gpios`, puis si la puissance périphérique est présente et suffisante. Il affirme que 3.3V devrait théoriquement suffire, mais prétend que certains appareils ont besoin de 3.8V ou même 4V. **Il s'agit d'une revendication de source historique non vérifiée, et non d'une instruction pour survolter un appareil : ne pas dépasser les limites de la carte ou des composants.** Même à une tension suffisante, vérifier la puissance disponible; la source mentionne les essais avec une alimentation externe. Ces essais exigent une conception de puissance vérifiée et des limites de tension sûres.

### 5.2 Pendu pendant la configuration {#52-hang-during-configuration}

```text
[ 0.459371] pci 0000:00:00.0: bridge configuration invalid ([bus 00-00]), reconfiguring
[ 0.459585] pci 0000:01:00.0: reg 0x10: initial BAR value 0x00000000 invalid
[ 0.460043] pci 0000:01:00.1: reg 0x10: initial BAR value 0x00000000 invalid
[ 0.460503] pci 0000:01:00.2: reg 0x10: initial BAR value 0x00000000 invalid
[ 0.460535] pci 0000:01:00.2: reg 0x14: initial BAR value 0x00000000 invalid
[ 0.460904] Bad mode in Error handler detected, code 0xbf000002 -- SError
[ 0.460919] Internal error: Oops - bad mode: 0 [#1] PREEMPT SMP
[ 0.466658] Modules linked in:
[ 0.466938] CPU: 5 PID: 1 Comm: swapper/0 Not tainted 4.4.55 #41
[ 0.467464] Hardware name: Rockchip RK3399 Excavator Board edp (Android) (DT)
[ 0.468089] task: ffffffc0f2160000 ti: ffffffc0f2168000 task.ti: ffffffc0f2168000
[ 0.468752] PC is at rockchip_pcie_rd_conf+0xb8/0x138
[ 0.469200] LR is at pci_bus_read_config_dword+0x78/0xbc
```

Dans cet exemple, le dispositif a fonctionné et complété le dénombrement, mais la communication a ensuite accroché. La source attribue la plupart de ces cas à une tension ou une puissance d'alimentation insuffisante.

### 5.3 Le PCIe PHY PLL RK3399 ne se verrouille pas {#53-rk3399-pcie-phy-pll-does-not-lock}

```text
[ 0.440803] rockchip-pcie f8000000.pcie: no vpcie3v3 regulator found
[ 0.440831] rockchip-pcie f8000000.pcie: no vpcie1v8 regulator found
[ 0.440854] rockchip-pcie f8000000.pcie: no vpcie0v9 regulator found
[ 1.443759] pll lock timeout!
[ 1.443826] phy phy-phy@e220.5: phy poweron failed --> -22
[ 1.443847] rockchip-pcie f8000000.pcie: fail to power on phy, err -22
[ 1.443968] rockchip-pcie: probe of f8000000.pcie failed with error -22
```

Vérifiez si `PCIE_AVDD_0V9` et `PCIE_AVDD_1V8` ont une tension normale et une capacité d'alimentation adéquate. La source spécifie une alimentation LDO pour ce rail; confirmez par rapport à la conception réelle de la carte.

### 5.4 Erreurs lorsque PCIe et USB 3.0 fonctionnent simultanément {#54-errors-when-pcie-and-usb-30-operate-simultaneously}

Le journal de sources suivant enregistre une erreur système lorsqu'un périphérique USB a été inséré pendant l'opération NVMe:

```text
[ 2.801962] Unhandled fault: synchronous external abort (0x96000210) at 0xffffff800936401c
[ 2.801997] Internal error: : 96000210 [#1] PREEMPT SMP
[ 2.803157] Modules linked in:
[ 2.803437] CPU: 2 PID: 146 Comm: nvme Not tainted 4.4.16 #146
[ 2.803949] Hardware name: rockchip,rk3399-firefly-mini (DT)
[ 2.804445] task: ffffffc07187d400 ti: ffffffc071910000 task.ti: ffffffc071910000
[ 2.805108] PC is at nvme_kthread+0x84/0x1f8
[ 2.805484] LR is at nvme_kthread+0x60/0x1f8
```

La source conclut que `PCIE_AVDD_0V9` est insuffisant ou instable, et suggère d'ajouter une capacité ou une tension croissante. Ceci est conservé pour la traçabilité, **pas comme modification approuvée**. Vérifier l'intégrité de la puissance et les cotes des composants/carte avant toute modification matérielle; ne pas augmenter la tension au-delà des limites spécifiées.

{% endraw %}
