---
title: 'Rockchip Linux SARADC: Pilotes V1/V2/V3, DMA et test'
description: 'Rockchip Linux SARADC: Pilotes V1/V2/V3, DMA et tests — V1.1.0 / V1.0.0'
excerpt: 'Rockchip Linux SARADC: Pilotes V1/V2/V3, DMA et test'
translation_key: 140-rockchip-linux-saradc
slug: 140-rockchip-linux-saradc
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- Linux
- SARADC
- DMA
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Linux SARADC: Pilotes V1/V2/V3, DMA et test

Chinois RK-KF-YF-079 V1.1.0 (8 pages) est la base de référence en quatre langues; des détails uniques en anglais V1.0.0 (7 pages) sont ajoutés séparément. Champ d'application chinois: Rockchip/Linux 4.4, 4.19, 5.10 et 6.1. Cette référence de plate-forme ne confirme pas une ArmSoM board , la génération SARADC, les broches, la tension de référence ou l'interface de test. Vérifiez sa MRT SoC, BSP et DTS; ne copiez pas indifféremment les numéros IRQ/canal. Aucune des deux sources n'a de chiffres techniques autonomes. Aucun essai d'échantillonnage matériel n'a été effectué.

> Aperçu de la source : 6 canaux, 10bit, 1MSPS à 13MHz ; le libellé chinois l'appelle un convertisseur numérique à analogique. Reconcile cette formulation et les canaux de test 0-7 ultérieurs avec la puce réelle, pas en changeant silencieusement les valeurs de source. Les deux exemples DTS utilisent des cellules io-canal sans # et associent 1.8V avec 1024; vérifiez la liaison/résolution réelle. Les registres de la section 6 contiennent à la fois 537 et 538, bien que l'explication originale ne mentionne que 537; les deux sont conservés.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)

## 1. pilote SARADC {#1-saradc-driver}

### 1.1 Fichier du pilote {#11-driver-file}

Chemin du pilote : `drivers/iio/adc/rockchip_saradc.c`

### 1.2 Configuration du nœud DTS {#12-dts-node-configuration}

Se référer à `Documentation/devicetree/bindings/iio/adc/rockchip-saradc.txt`. Paramètres clés:

- `interrupts = <GIC_SPI 62 IRQ_TYPE_LEVEL_HIGH 0>;`: interrompre la conversion.
- `io-channel-cells = <1>;`: doit être 1; voir iio-bindings.txt.
- `vref-supply = <&vccadc_ref>;` : définissez la tension de référence du matériel. La source donne un maximum de 1.8V correspondant à la valeur SARADC 1024, avec une relation tension linéaire/ADC.

## 2. Utilisation du SARADC {#2-using-saradc}

### 2.1 Aperçu {#21-overview}

Dans un cas d'IIO, SARADC a besoin d'un `struct iio_dev` initialisé et enregistré par `iio_device_register(indio_dev)`; voir `rockchip_saradc_probe`.

Une utilisation majeure est adc-key. Son pilote de clé dépend du cadre d'entrée: initialiser `struct input_polled_dev` et s'enregistrer en utilisant `input_register_polled_device(poll_dev);`; voir `adc_keys_probe` dans `drivers/input/keyboard/adc-keys.c`.

Utilisez getevent pour tester les clés. En supposant que adc-key est event0, `getevent -s /dev/input/event0` suit cette chaîne d'appels:

```text
adc_keys_poll -> iio_read_channel_processed -> iio_channel_read -> chan->indio_dev
->info->read_raw(rockchip_saradc_read_raw) -> iio_convert_raw_to_processed_unlocked
```

Il s'agit de la voie d'échantillonnage complète à clé adc et peut être utilisé pour suivre l'exploitation du SARADC.

### 2.2 Flux de travail {#22-workflow}

#### 2.2.1 Configuration de prélèvement {#221-sampling-configuration}

`rockchip_saradc_read_raw` configure l'échantillonnage. Dans le pilote, il est principalement implémenté par le callback `start` de `struct rockchip_saradc_data`; les différences de configuration entre les trois versions se situent donc principalement dans ce callback.

##### 2.2.1.1 rockchip_saradc_start_v1 {#2211-rockchip_saradc_start_v1}

```text
writel_relaxed(8, info->regs + SARADC_DLY_PU_SOC);
```

Réglez le délai entre la mise en marche et le démarrage du prélèvement.

```text
writel(SARADC_CTRL_POWER_CTRL | (chan->channel & SARADC_CTRL_CHN_MASK) |
SARADC_CTRL_IRQ_ENABLE,info->regs + SARADC_CTRL);
```

Réglez le canal de prélèvement, activez les interruptions et commencez l'échantillonnage. Ce sont les principales étapes de configuration V1.

##### 2.2.1.2 rockchip_saradc_start_v2 {#2212-rockchip_saradc_start_v2}

```text
writel_relaxed(0xc, info->regs + SARADC_T_DAS_SOC);
writel_relaxed(0x20, info->regs + SARADC_T_PD_SOC);
```

Configurer la compatibilité PHY.

```text
val = FIELD_PREP(SARADC2_EN_END_INT, 1);
val |= SARADC2_EN_END_INT << 16;
writel_relaxed(val, info->regs + SARADC2_END_INT_EN);
```

Activez l'interruption END_INT.

```text
val = FIELD_PREP(SARADC2_START, 1) |
    FIELD_PREP(SARADC2_SINGLE_MODE, 1) |
    FIELD_PREP(SARADC2_CONV_CHANNELS, chn);
val |= (SARADC2_START | SARADC2_SINGLE_MODE | SARADC2_CONV_CHANNELS) << 16;
writel(val, info->regs + SARADC2_CONV_CON);
```

Réglez le mode et le canal de prélèvement, puis commencez le prélèvement.

##### 2.2.1.3 rockchip_saradc_start_v3 {#2213-rockchip_saradc_start_v3}

La configuration V3 non-DMA est la même que celle du mode V2. Le mode V3 DMA appelle rockchip_saradc_start_v3_dma.

###### 2.2.1.3.1 rockchip_saradc_start_v3_dma {#22131-rockchip_saradc_start_v3_dma}

```text
writel_relaxed(0x11, info->regs + SARADC_T_DAS_SOC);
writel_relaxed(0x20, info->regs + SARADC_T_PD_SOC);
writel_relaxed(0x0, info->regs + SARADC_T_SEL_SOC);
```

Configurer la compatibilité PHY.

```text
val = FIELD_PREP(SARADC3_PMASTER_EN, 1);
val |= SARADC3_PMASTER_EN << 16;
writel_relaxed(val, info->regs + SARADC3_FIFO_CON);
```

Activer la fonctionnalité FIFO.

```text
writel_relaxed((u64)info->dma_phys >> 32, info->regs + SARADC3_PADDR_BASE_H);
writel_relaxed(((u32)info->dma_phys) >> 2, info->regs + SARADC3_PADDR_BASE_L);
```

Configurez l'adresse de tampon de destination DMA.

```text
writel_relaxed((SARADC3_DMA_SIZE >> 2) - 1, info->regs + SARADC3_PADDR_OFF_MAX);
```

Configurez la taille du tampon d'écriture DMA.

```text
val = FIELD_PREP(SARADC3_EN_END_MAX_INT, 1);
val |= SARADC3_EN_END_MAX_INT << 16;
writel_relaxed(val, info->regs + SARADC2_END_INT_EN);
```

Configurez l'interruption MAX_INT.

```text
val = BIT(chn) << 16 | BIT(chn);
writel_relaxed(val, info->regs + SARADC3_AUTO_CH_EN);
```

Réglez le canal sélectionné en mode automatique.

```text
val = FIELD_PREP(SARADC2_START, 1) |
    FIELD_PREP(SARADC3_AUTO_MODE, 1) |
    FIELD_PREP(SARADC2_CONV_CHANNELS, chn);
val |= (SARADC2_START | SARADC3_AUTO_MODE | SARADC2_CONV_CHANNELS) << 16;
writel(val, info->regs + SARADC2_CONV_CON);
```

Configurer le mode de prélèvement continu et commencer le prélèvement.

#### 2.2.2 Attendre la fin de l'échantillonnage {#222-wait-for-sampling-completion}

```text
wait_for_completion_timeout(&info->completion, SARADC_TIMEOUT)
```

#### 2.2.3 Lire les données {#223-read-data}

L'achèvement génère une interruption. `rockchip_saradc_isr` appelle `rockchip_saradc_read` pour stocker l'échantillon dans `info->last_val`, réveille `rockchip_saradc_read_raw` et le retourne par `*val = info->last_val`. Les implémentations pour les versions sont les suivantes:

```text
rockchip_saradc_read_v1
rockchip_saradc_read_v2
rockchip_saradc_read_v3
```

Les fonctions de lecture sont simples et ne sont pas analysées plus loin dans la source.

#### 2.2.4 Éteignez SARADC {#224-turn-saradc-off}

Appelez la fonction suivante pour désactiver SARADC. Seul V1 nécessite un arrêt manuel; V2/V3 s'arrête automatiquement après l'échantillonnage.

```text
rockchip_saradc_power_down
```

#### 2.2.5 Résumé {#225-summary}

Un cycle complet configure et permet SARADC par `rockchip_saradc_read_raw`, commence l'échantillonnage et attend une interruption. Le gestionnaire efface l'interruption, lit l'échantillon, réveille `rockchip_saradc_read_raw`, retourne l'échantillon et ferme SARADC.

## 3. Configuration du noyau {#3-kernel-configuration}

```text
Symbol: ROCKCHIP_SARADC [=y]
Type  : tristate
Prompt: Rockchip SARADC driver
    Location:
        -> Device Drivers
            -> Industrial I/O support (IIO [=y])
(1)             -> Analog to digital converters
    Defined at drivers/iio/adc/Kconfig:319
    Depends on: IIO [=y] && (ARCH_ROCKCHIP [=y] || ARM && COMPILE_TEST [=n]) &&
    RESET_CONTROLLER [=y]
```

## 4. Interfaces communes SARADC {#4-common-saradc-interfaces}

1. Obtenir des valeurs ADC de l'espace utilisateur; * est le numéro de canal:

```sh
cat /sys/bus/iio/devices/iio\:device0/in_voltage*_raw
```

Par exemple, canal0:

```sh
cat /sys/bus/iio/devices/iio\:device0/in_voltage0_raw
```

2. Interfaces de noyau : `iio_read_channel_raw()` obtient la valeur ADC ; `iio_read_channel_processed()` obtient la tension.

## 5. Améliorations de V2/V3 {#5-v2v3-improvements}

V2 est incompatible avec V1 et ajoute des modes d'intervalle de seuil et d'échantillonnage automatique.

V3 est compatible avec V2 et ajoute des écritures DMA à la mémoire externe.

## 6. Interface d'essai {#6-test-interface}

Activer :

```text
CONFIG_ROCKCHIP_SARADC_TEST_CHN
```

Cela crée un nœud saradc_test_chn sous sys. Localiser son chemin complet:

```text
echo chn > /sys/full_path_of_saradc_test_chn/saradc_test_chn
```

Pour les valeurs de chn 0–7, le canal correspondant est échantillonné en continu et les sorties du port série:

```text
chn[0] val = 537
chn[0] val = 537
chn[0] val = 538
```

La source décrit ce log comme étant le canal 0 ayant la valeur de l'échantillon 537.

```text
echo 8 > /sys/full_path_of_saradc_test_chn/saradc_test_chn
```

Écrire une valeur supérieure au nombre maximal de canaux valide, par exemple 8, pour arrêter l'échantillonnage.

## Supplément V1.0.0 anglais: ancienne mise en œuvre de V1 {#english-v100-supplement-older-v1-implementation}

Les pages 5 à 6 en anglais précisent un délai de 8 cycles de sclk et énumèrent explicitement la mise en marche, la sélection des canaux, l'interruption et le démarrage de l'échantillonnage. Après l'achèvement et l'interruption, l'échantillon est affecté à val; `iio_convert_raw_to_processed_unlocked` le convertit en tension. L'ancien ISR lit directement SARADC_DATA, puis écrit 0 pour effacer l'interruption et désactiver SARADC :

```c
*val = info->last_val;
info->last_val = readl_relaxed(info->regs + SARADC_DATA);
writel_relaxed(0, info->regs + SARADC_CTRL);
```

{% endraw %}
