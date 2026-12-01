---
title: 'Rockchip Linux WDT: Pilote, alimentation, délais et contre-arrêt'
description: 'Rockchip Linux WDT: Pilote, alimentation, délais et contre-arrêt — V1.3.0 / V1.2.1'
excerpt: 'Rockchip Linux WDT: Pilote, alimentation, délais et contre-arrêt'
translation_key: 172-rockchip-linux-wdt
slug: 172-rockchip-linux-wdt
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Linux
- WDT
- Chien de garde
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Linux WDT: Pilote, alimentation, délais et contre-arrêt

Référence de la plate-forme ArmSoM sur la base de chinois RK-KF-YF-078 V1.3.0 (Linux 4.4/4.19/5.10/6.1); anglais V1.2.1 liste les noyaux seulement jusqu'au 5.10. Vérifier la configuration réelle de la carte, BSP, noyau et s'enregistrer contre sa SoC/TRM ; ce n'est pas une revendication de support universel ArmSoM. L'explication du GRF RK356X en anglais seulement est conservée ci-dessous. Aucune des deux sources ne contient de chiffres techniques indépendants. Aucun exemple n'a été exécuté ou matériel testé.

Source mises en garde : RK3506 devmem utilise `0x0xff288028`, contrairement à io , `0xff288028`. RK3588 pause `0x00010001` et reprendre `0x00100000` ont différents masques dans les deux sources. Les valeurs sont conservées, non approuvées pour exécution : vérifiez d'abord la CRT/le PSF réel. L'exemple 100MHz indique 21 secondes (environ 21,47 secondes mathématiquement); sa formule originale est retenue. Le comportement de fermeture/V/non-dépassement dépend du pilote/du noyau réel. Register écrit ou arrête l'alimentation peut redémarrer l'appareil.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)

## 1. pilote WDT {#1-wdt-driver}

### 1.1 Fichier du pilote {#11-driver-file}

Localisation du pilote : `drivers/watchdog/dw_wdt.c`.

### 1.2 Configuration du nœud DTS {#12-dts-node-configuration}

Voir `Documentation/devicetree/bindings/watchdog/dw_wdt.txt`. Les paramètres pertinents sont les suivants:

`interrupts = <GIC_SPI 120 IRQ_TYPE_LEVEL_HIGH 0>;`

En mode interruption, une interruption est déclenchée d'abord; un signal de réinitialisation suit après une autre période de temps d'arrêt.

`clocks = <&cru PCLK_WDT>;`

Cette horloge entraîne WDT et détermine chaque période de comptage.

## 2. Utilisation de WDT {#2-using-wdt}

Une application contrôle le chien de garde par `/dev/watchdog`, comme dans l'exemple suivant.

```text
int main(void)
{
    int fd = open("/dev/watchdog", O_WRONLY);    // open starts watchdog
    int ret = 0;
    if (fd == -1) {
        perror("watchdog");
        exit(EXIT_FAILURE);
    }
    while (1) {
        ret = write(fd, "\0", 1);      // write feeds watchdog
        if (ret != 1) {
            ret = -1;
            break;
        }
        sleep(10);
    }
    close(fd);
    return ret;
}
```

À propos de `close()` :

1. Normalement, après l'arrêt de l'alimentation `close()` et le chien de garde redémarre finalement le système. `echo A > /dev/watchdog` écrit un personnage autre que le majuscule V. Il exécute open/write/close en séquence; le délai de sortie du chien de garde provoque alors un redémarrage du système.

2. Appelez `write(fd, "V", 1);` avant `close()` : écrire uppercase V fait que le noyau continue à se nourrir, de sorte que le système ne redémarre pas automatiquement. Exemple : `echo V > /dev/watchdog`. Contrairement à l'étape 1, le framework de watchdog détecte la zone supérieure V et lance un minuteur du noyau à alimenter automatiquement après la fermeture.

3. Activer `CONFIG_WATCHDOG_NOWAYOUT` et répéter l'étape 2: le noyau ne continue pas à se nourrir et le système redémarre.

## 3. Configuration du noyau {#3-kernel-configuration}

```text
Symbol: WATCHDOG [=y]
Type  : boolean
Prompt: Watchdog Timer Support
    Location:
(1) -> Device Drivers
    Defined at drivers/watchdog/Kconfig:6
```

## 4. Foire aux questions {#4-frequently-asked-questions}

### 4.1 Impossible d’arrêter le WDT {#41-wdt-cannot-be-stopped}

WDT n'a pas de registre de contrôle d'arrêt correspondant; il ne peut être arrêté qu'en désactivant son horloge ou en appliquant une remise à zéro souple. Sur certaines puces, les opérations d'horloge/reset sont limitées à l'environnement sécurisé. Les nouveaux SoC soutiennent indirectement l'arrêt de la TDE par le biais de registres externes du FRG. Les SoC pris en charge sont listés dans la section Fonction pause.

### 4.2 Résolution du TED {#42-wdt-resolution}

La TDE ne présente que 16 niveaux avec de grandes différences de dénombrement entre les niveaux adjacents; le comptage à grain fin n'est donc pas possible.

```text
0000: 0x0000ffff
0001: 0x0001ffff
0010: 0x0003ffff
0011: 0x0007ffff
0100: 0x000fffff
0101: 0x001fffff
0110: 0x003fffff
0111: 0x007fffff
1000: 0x00ffffff
1001: 0x01ffffff
1010: 0x03ffffff
1011: 0x07ffffff
1100: 0x0fffffff
1101: 0x1fffffff
1110: 0x3fffffff
1111: 0x7fffffff
```

Pour une horloge WDT 100 MHz, la source donne un délai maximum de `0x7fffffff / 100MHz = 21 seconds`. Réglez l'horloge WDT correspondante si un délai plus long est nécessaire.

### 4.3 Arrêt du compteur {#43-pausing-the-counter}

Rockchip , `io` ou BusyBox `devmem` peut faire une pause et reprendre le comptage. Configurez ces deux options de noyau. Activer :

```text
CONFIG_DEVMEM
```

Désactiver :

```text
CONFIG_STRICT_DEVMEM
```

Les adresses suivantes sont des registres de TED externes. Consultez le chapitre du GRF de la MRT de puce pertinente.

| Puce | Pause | Résumé |
| --- | --- | --- |
| RK356X | io -4 0xfdc60504 0x00100010 ou devmem dermem dermem 0xfdc60504 32 0x00100010 | io -4 0xfdc60504 0x00100000 ou de la boîte à rendez-vous occupée 0xfdc60504 32 0x00100000 |
| RK3588 | io -4 0xfd58c000 0x00010001 ou devmem dermem dermem 0xfd58c000 32 0x00010001 | io -4 0xfd58c000 0x00100000 ou de la boîte à tâches devmem 0xfd58c000 32 0x00100000 |
| RV1126B | io -4 0x2010000c 0x04000400 ou devmem deboite occupée 0x2010000c 32 0x04000400 | io -4 0x2010000c 0x04000000 ou devmem dermem dermem 0x2010000c 32 0x04000000 |
| RV1103B | io -4 0x20150008 0x00020002 ou devmem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem | io -4 0x20150008 0x00020000 ou devmem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem dervem |
| RK3506 wdt0 | io -4 0xff288028 0x1 ou de la boîte occupée devmem 0x0xff288028 32 0x1 | io -4 0xff288028 0x0 ou devmem dermem dermem 0x0xff288028 32 0x0 |
| RK3506 wdt1 | io -4 0xff288028 0x4 ou devmem dermem dermem 0x0xff288028 32 0x4 | io -4 0xff288028 0x0 ou devmem dermem dermem 0x0xff288028 32 0x0 |
| RK2118 | io -4 0x50210028 0x10001 ou devmem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dervem dervem dermem derveam dervem dervem dervem dervem dervem dervec dervem dervem dervem | io -4 0x50210028 0x10000 ou devmem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermeam dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dervec dervem derveam dermer dervem dervem derveam dervem dervem dervem dervec dervec dervec dervec derceeurc dervec dervec dervec |
| RK3576 | io -4 0x2600a010 0x400040 ou devmem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem derveam dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermeam dermer dermem dermem dermeear derveam derveam derveam derveam derveam derveam derveam der derveam der derveam derveam derveam derveunc der derveam derveur derveuns per derveunc derveam derveundvc derveunc derveunc derveunc derveunc derveunc der derveunc derc derveunc derveund derveunc derc der der derrc derc derc derc der derc der der der der der der der der derc derc derc derc derc der der der derc derrc dert derc derc derc derc derc derc derc derc derc derc derc derc derc derc derc derc derc derc derc derc derc derc derc derc derc derc derc derc der | io -4 0x2600a010 0x400000 ou devmem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem derveam dermem dermem dermem dermem dermem dermem dermem dermem dermem dermer dermem dermer dermer dermem dermer dermeear dermer derveam derveam derveam derveam derveur derveam dervec derver derveunceeer derver derverveunc derververc der derveunc |
| RK3528 | io -4 0xff380000 0x00100010 ou devmem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermem dermeam dermem dermem dermerveam dermem dermem dermem dermem dermer dermer dermer dermer dermer dermer dermer dermer dermer derveam derveam derver derveur derveuncer derver derverver derververver derver derver derverververveear derverver derveur derveur derveureereeureeervercsprc | io -4 0xff380000 0x00100000 ou de la boîte à tâches devmem 0xff380000 32 0x00100000 |

Selon la source, les puces non énumérées dans ce tableau ne supportent pas l'arrêt.

Anglais V1.2.1 §4.3 ajoute que `0xfdc60504` est SYS_GRF registre GRF_SOC_CON1: écrire 1 à bit4 pauses compter et écrire 0 reprend; les 16 bits supérieurs sont des bits écriture-masque. La nouvelle table chinoise n'a pas élargi ce détail; elle est conservée à partir de la source anglaise.

{% endraw %}
