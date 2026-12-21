---
title: 'RK3572 Android et RT-Thread AMP: ressources, intégration et acceptation du firmware'
description: Un guide d'ingénierie pour les combinaisons RK3572 AP/MCU, mémoire partagée, RPMsg, propriété GPIO, images correspondantes et validation par étapes.
excerpt: Un guide d'ingénierie pour les combinaisons RK3572 AP/MCU, mémoire partagée, RPMsg, propriété GPIO, images correspondantes et validation par étapes.
translation_key: rk3572-android-rtthread-amp-integration
slug: rk3572-android-rtthread-amp-integration
lang: fr
date: '2026-11-17'
author: ArmSoM
category: linux
products: []
reference_products: []
tags:
- RK3572
- Android
- Filetage RT
- AMP
- Message RPM
- ArmSoM
content_type: platform-reference
evidence_label: Référence de la plateforme
image: /assets/engineering-guides-20261117/rk3572-amp-en.webp
social_image: /assets/engineering-guides-20261117/rk3572-amp-en.webp
social_image_alt: 'RK3572 AMP: allouer les ressources avant le démarrage'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

**La propriété des ressources est la première tâche RK3572 AMP – pas simplement la compilation RT-Thread.** Android et le firmware auxiliaire doivent convenir sur la mémoire, les périphériques, les interruptions et les points d'entrée avant qu'un design puisse quitter l'interface utilisateur et le réseau sur Android tout en attribuant le travail de contrôle sélectionné à un autre noyau.

Ce guide d'évaluation ArmSoM utilise l'enregistrement de projet **RK3572 EVB1, Android 16 et Linux 6.12** fourni. Ce n'est pas un tutoriel d'image validé pour un produit ArmSoM RK3572. Les adresses, les chemins et la configuration appartiennent à cet exemple de base. La capture d'écran se termine pendant les instructions de récupération; les étapes manquantes ne sont pas reconstruites.

![RK3572 AMP: allouer les ressources avant le démarrage](/assets/engineering-guides-20261117/rk3572-amp-en.svg)

## 1. Choisir l'une des quatre combinaisons {#1-select-one-of-four-combinations}

| Combinaison | Ressources auxiliaires | Firmware | Exigences pour Android |
| --- | --- | --- | --- |
| 1 | A. CPU3 | Coffret de protection contre les étincelles | Supprimez ce noyau de la propriété Linux SMP |
| 2 | A. CPU3 | Filetage RT | Même, avec l'architecture AP et l'entrée correspondantes |
| 3 | RISC-V UCM | Coffret de protection contre les étincelles | Les cœurs AP restent pour Android ; répartissez les périphériques séparément |
| 4 | RISC-V UCM | Filetage RT | Chemin principal dans ce guide; firmware construit indépendamment |

Les images AP et MCU ne sont pas interchangeables car elles sont toutes deux nommées `amp.img`. L'exemple de sortie AP est `rk3572-64/Image/amp.img`; la sortie MCU est `rk3572-mcu/Image/amp.img`. Les chemins de démarrage AP et MCU sont différents.

RPMsg fournit des messages interprocesseurs, et non une protection automatique des ressources partagées. La documentation Linux note que les processeurs distants peuvent accéder à la mémoire physique et aux périphériques, ce qui rend importantes les restrictions d'accès au canal et aux messages. [Linux RPMsg](https://docs.kernel.org/staging/rpmsg.html)

## 2. Pin dépôts, chaîne d'outils et de la construction de portée {#2-pin-repositories-toolchain-and-build-scope}

Utilisez une version correspondante de `u-boot`, `rkbin`, `kernel-6.12`, `device/rockchip` et `rt-thread-rk3572`. `build.sh` d'Android n'est pas le constructeur RT-Thread: le firmware auxiliaire est construit séparément.

Pour le chemin MCU ci-dessous, remplacer l'emplacement de la chaîne d'outils par un véritable chemin absolu et confirmer la version du compilateur requise par le SDK:

```bash
cd rt-thread-rk3572/bsp/rockchip/rk3572-mcu
export RTT_EXEC_PATH=/absolute/path/to/riscv-toolchain/bin
test -x "$RTT_EXEC_PATH/riscv64-unknown-elf-gcc"
scons --menuconfig
scons -j8
./mkimage.sh
```

`RT_USING_RPMSG_LITE` permet la pile de messagerie. Les commandes d'essai peuvent dépendre des options `RT_USING_COMMON_TEST` et GPIO/WDT. Gardez la sortie `.config`, `rtconfig.h` et la sortie réelle cohérente. L'exemple `mkimage.sh` enveloppe `rtt.bin` dans `Image/amp.img` formaté par FIT, avec l'adresse de charge MCU `0x45000000`; ce n'est pas une valeur par défaut pour les autres BSP.

## 3. Les deux parties doivent s'entendre sur la mémoire réservée {#3-both-sides-must-agree-on-reserved-memory}

Il s'agit de l'allocation du projet source, prévue pour comparaison plutôt que pour réutilisation directe sur des cartes arbitraires.

| Région | Socle | Réserve |
| --- | --- | --- |
| mcu_reserved | 0x45000000 | 2 Mio |
| amp_shmem_reserved | 0x45200000 | 2 Mio |
| rpmsg_reserved | 0x45400000 | 2 Mio |
| rpmsg_dma_reserved | 0x45600000 | 2 Mio |
| amp_reserved | 0x45800000 | 32 Mio |
| amp_uart_reserved | 0x47800000 | 128 KB |

La fin exclusive de `amp_reserved` est `0x47800000`, adjacente à la région suivante sans chevauchement. L'entrée AP CPU3 source est `0x46400000`, distincte de l'entrée MCU.

L'exemple RPMsg ne cartographie que la zone de vring `0x20000`-octet et renvoie à un pool DMA séparé par `memory-region`. La taille de la réserve, la taille des cartes et la capacité de charge utile sont des concepts différents:

```dts
rpmsg: rpmsg@45400000 {
    compatible = "rockchip,rpmsg";
    mbox-names = "rpmsg-rx", "rpmsg-tx";
    mboxes = <&mailbox0 0 &mailbox3 0>;
    rockchip,vdev-nums = <1>;
    rockchip,link-id = <0x03>;
    reg = <0x0 0x45400000 0x0 0x20000>;
    memory-region = <&rpmsg_dma_reserved>;
    status = "okay";
};
```

Correspondez à la configuration de la télécommande rpmsg-lite `rockchip,link-id`, aux boîtes aux lettres et aux adresses. `0x03` est la valeur source, et non pas quelque chose de déduit d'un nom de canal. Inspectez les scripts de l'arborescence et du linker fusionnés : les deux côtés peuvent compiler avec succès en utilisant différentes mémoires.

## 4. Configuration du noyau et du tableau Android {#4-android-kernel-and-board-configuration}

La source utilise une base de référence autre que l'ICG. Cela n'établit pas que chaque plate-forme AMP doit désactiver GKI; vérifiez d'abord la combinaison prise en charge par le SDK cible.

```makefile
BOARD_BUILD_GKI := false
PRODUCT_KERNEL_CONFIG += rockchip_amp.config
BOARD_WITH_SPECIAL_PARTITIONS += amp:4M
```

Exemple de paramètres du noyau :

```text
CONFIG_ROCKCHIP_AMP=y
CONFIG_MAILBOX=y
CONFIG_ROCKCHIP_MBOX=y
CONFIG_RPMSG=y
CONFIG_RPMSG_VIRTIO=y
CONFIG_RPMSG_NS=y
CONFIG_RPMSG_ROCKCHIP_MBOX=y
CONFIG_RPMSG_TTY=y
CONFIG_VIRTIO=y
```

La source comprend `rk3572-amp.dtsi` après `rk3572-android.dtsi`. Seuls ses combinaisons AP CPU3 désactivent le nœud CPU correspondant:

```dts
&cpu_l3 {
    status = "disabled";
};
```

Ne pas appliquer inutilement cette modification à une combinaison de CUM. `nproc` peut refléter l'état en ligne ou l'affinité du processus et n'est pas une preuve de propriété autonome; corréler les derniers DTS, la liste en ligne CPU et les journaux de démarrage.

## 5. Attribuer des périphériques, des interruptions et des GPIO {#5-assign-peripherals-interrupts-and-gpio}

Lorsqu'un périphérique se déplace vers le noyau distant, inspecter le nœud Linux, les horloges, les réinitialise, pinctrl, DMA et les interrompre ensemble. Désactiver un nœud de pilote ne libère pas automatiquement chaque ressource.

`amp-irqs` de la branche source utilise des ID GIC globaux d'interruption. Pour une interruption DTS tapée explicitement comme SPI, appliquez la conversion `+32` de la liaison exactement une fois. Ce n'est pas un IRQ virtuel Linux attribué dynamiquement ; ne copiez pas directement le numéro de gauche dans `/proc/interrupts`.

La propriété de GPIO peut fonctionner à la granularité banque/sortie plutôt qu'à des goupilles individuelles arbitraires. L'auteur source signale Android touch échec après l'initialisation MCU prend une banque GPIO et propose de reporter l'acquisition d'interruption. Le patch complet n'a pas été fourni, donc **un fragment de capture d'écran n'est pas présenté comme une correction universelle vérifiée** du pilote. Inventoriez tous les utilisateurs de Linux et de MCU de la banque et vérifiez les règles de partage et de propriété réelles du pilote.

## 6. Faire du micrologiciel auxiliaire une partie d'une construction reproductible {#6-make-auxiliary-firmware-part-of-a-reproducible-build}

L'entrée source Android build est montrée ci-dessous. Vérifier d'abord les significations des options et les répertoires de sortie dans votre script :

```bash
./build.sh -ACKUu
ls -lh rockdev/Image-rk3572_a16/
sha256sum rockdev/Image-rk3572_a16/amp.img
```

| Sortie | Révision |
| --- | --- |
| `boot.img` | Amandes, DTS, AMP et RPMsg correspondent à la combinaison choisie |
| `uboot.img` | Type de firmware et chemin de chargement correct |
| `amp.img` | Architecture, métadonnées FIT, entrée et contrat à mémoire partagée |
| `parameter.txt` | Les règles de dimension, de présentation et d'emballage |
| `update.img` | Les versions correctes de chaque image requise sont incluses |

Si l'emballage recrée `rockdev`, une copie manuelle unique de `amp.img` peut disparaître dans la prochaine construction. Intégrer la copie et une vérification de la défaillance du fichier manquant dans la compilation, et enregistrer les hashes. L'extrait de la source qui manque peut aider à déboger, mais l'emballage de production ne doit pas omettre silencieusement le firmware requis.

## 7. Vérifications préalables au déploiement et validation par étapes {#7-pre-deployment-checks-and-staged-validation}

Ces requêtes n'écrivent pas de partitions. L'accès au journal peut nécessiter une image de développement; conserver toute défaillance :

```bash
adb shell cat /sys/devices/system/cpu/online
adb shell ls -l /dev/ttyRPMSG0
adb shell dmesg | grep -Ei 'amp|rpmsg|mailbox'
adb shell cat /proc/interrupts
adb shell ls -l /dev/block/by-name/
```

Pour le déploiement initial ou une table de partition modifiée, utilisez un ensemble complet de firmware vérifié contre la carte, le stockage, le chargeur, les signatures et la mise en page. Sauvegarder les données et d'établir la récupération d'abord. La commande image complète de la source suit; **il écrit le firmware et n'est pas une requête diagnostique**. Utilisez-le uniquement pour le périphérique de développement confirmé en mode de mise à niveau approprié:

```bash
./upgrade_tool uf update.img
```

Aucune recette fixe `/dev/block/sda13` ou LBA-write n'est fournie ici, et la section manquante de récupération de Maskrom n'est pas inventée. Les modifications apportées aux partitions invalident ces hypothèses. La mise à jour de `amp` nécessite également une mise en page inchangée, des images compatibles et un chemin de récupération.

Valider dans l'ordre : U-Boot charge l'image à distance ; console/logs à distance ; nom et paramètres RPMsg apparaissent ; petits messages passent avec des vérifications de longueur ; l'application tourne ; touche/réseau/stockage fonctionnent simultanément ; redémarrage, perte de puissance, suspension et récupération passe. L'exemple `/dev/ttyRPMSG0` est un point d'observation, et non un nœud garanti sur chaque image.

Une botte réussie n'établit pas de performance en temps réel. Enregistrer la charge, la méthode de mesure, la latence et la récupération des défauts dans le pire des cas. Le [Guide AMP ArmSoM](/fr/articles/022-rockchip-amp/) explique les concepts de fond, mais les paramètres pour d'autres SoC ne remplacent pas la configuration RK3572. [Enregistrement de projet fourni](https://mp.weixin.qq.com/s/LZsdrAUAg8sIBmwEcc1PAw)

## Produits et lectures complémentaires {#products-and-further-reading}

Commencez une évaluation de ArmSoM avec le RK3588 -sur base [Sige7](https://www.armsom.org/sige7), [AIM7](https://www.armsom.org/aim7) ou [ LM7](https://www.armsom.org/lm7) ou RK3576 - basée sur [ CM5](https://www.armsom.org/cm5) et [Sige5](https://www.armsom.org/sige5) . Vérifiez les interfaces et les images disponibles dans le [Sige7](https://docs.armsom.org/armsom-sige7), [CM5](https://docs.armsom.org/armsom-cm5) et [Sige5](https://docs.armsom.org/armsom-sige5) documentation. Ces liens soutiennent la sélection des produits; ils ne certifient pas toutes les combinaisons SDK discutées ici.
