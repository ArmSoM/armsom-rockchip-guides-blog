---
title: 'Guide de développement de Rockchip Linux PWM : Configuration, Capture, Filtre, IR et génération d''onde'
description: 'Guide du développeur de Rockchip Linux PWM: Configuration, Capture, Filtre, IR et génération d''onde — V3.6.0'
excerpt: 'Guide du développeur de Rockchip Linux PWM: Configuration, Capture, Filtre, IR et génération d''onde — V3.6.0'
translation_key: 128-rockchip-linux-pwm
slug: 128-rockchip-linux-pwm
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- PWM
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Source RK-KF-YF-029 V3.6.0. La modulation de largeur d'impulsion (PWM) utilise une sortie numérique de microprocesseurs pour contrôler les circuits analogiques et est largement utilisée dans la mesure, les communications, le contrôle de puissance et la conversion. Ce guide complet couvre les fonctionnalités de Rockchip PWM, l'utilisation et le dépannage. Référence de la plate-forme uniquement : vérifier le panneau ArmSoM SoC, SDK/BSP, noyau, canal PWM, IOMUX et domaine tension. Aucune validation matérielle ArmSoM; pas tous les tableaux prennent en charge toutes les fonctionnalités énumérées. Le chinois utilise des chiffres de source chinois; l'anglais/russe/allemand utilisent des chiffres de source anglaise. Les commandes sont des exemples sources et n'ont pas été exécutées sur du matériel.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux/kernel)

| SoC | Amande source minimum |
| --- | --- |
| RK3036 | Linux 4.4 |
| RK312X/PX3SE | Linux 4.4 |
| RK3288 | Linux 4.4 |
| RK322X/RK312XH | Linux 4.4 |
| RK3308 | Linux 4.4 |
| RK322XH/RK332X | Linux 4.4 |
| RK3326/PX30 | Linux 4.4 |
| RK3368/PX5 | Linux 4.4 |
| RK3399 | Linux 4.4 |
| RK1808 | Linux 4.4 |
| RV1109/RV1126 | Linux 4.19 |
| RK356X | Linux 4.19 |
| RK3588 | Linux 5.10 |
| RV1103/RV1106 | Linux 5.10 |
| RK3528 | Linux 4.19 |
| RK3562 | Linux 5.10 |
| RK3576 | Linux6.1 |
| RV1103B | Linux 5.10 |
| RK3506 | Linux6.1 |
| RV1126B | Linux6.1 |

<!-- en PDF p.5 -->

## 1. pilote {#1-driver}

<!-- en PDF p.5 -->

### 1.1 pilote de noyau {#11-kernel-driver}

<!-- en PDF p.5 -->

#### 1.1.1 Fichiers du pilote {#111-driver-files}

<!-- en PDF p.5 -->

Linux-5.10 et ci-dessous:

<!-- en PDF p.5 -->

```text
drivers/pwm/pwm-rockchip.c
```

<!-- en PDF p.5 -->

Linux-6.1 et au-dessus:

<!-- en PDF p.5 -->

```text
drivers/pwm/pwm-rockchip.c
drivers/pwm/pwm-rockchip-test.c
```

<!-- en PDF p.5 -->

Linux-6.1 commence à prendre en charge le pilote PWM v4. PWM v1-v3 supporté par Linux-5.10 et ci-dessous partagent l'interface v1, ci-après dénommée collectivement PWM v1. Linux-6.1 ajoute un nouveau pilote de test pour tester les fonctions et localiser les problèmes. Il est également utilisé comme exemple d'application de diverses fonctions PWM. CONFIG_PWM_ROCKCHIP_TEST doit être activé pour l'utiliser.

<!-- en PDF p.5 -->

#### 1.1.2 Configuration DTS {#112-dts-configuration}

<!-- en PDF p.5 -->

Dans DTS, les nœuds PWM sont habituellement référencés par d'autres pilotes, où PWM est configuré et utilisé par diverses interfaces fournies par le cadre PWM. Cette section prend comme exemple un pilote de rétroéclairage commun. PWM v1 :

<!-- en PDF p.5 -->

```text
backlight: backlight {
    compatible = "pwm-backlight";
    pwms = <&pwm5 0 25000 0>;
    ......
};
```

<!-- en PDF p.5 -->

PWM v4 :

<!-- en PDF p.5 -->

```text
backlight: backlight {
    compatible = "pwm-backlight";
    pwms = <&pwm1_6ch_1 0 25000 0>;
    ......
};
```

<!-- en PDF p.5 -->

PWM v1 et PWM v4 sont nommés différemment. PWM v1 utilise pwmX: controller id X / 4, canal id X % 4. PWM v4 utilise pwmX_Ych_Z: X est l'id du controller, Y son nombre total de canaux, et Z l'id du canal. Linux-4.4 et supporte ensuite 3 paramètres PWM au lieu des 2 utilisés par Linux-3.10; le nombre correspond à #pwm-cells. Voir Documentation/devicetree/bindings/pwm/pwm.txt. Les paramètres sont décrits ci-dessous.

<!-- en PDF p.5 -->

Le paramètre 1 est index (index par puce du PWM à demander), fixé à 0. Chaque canal PWM Rockchip correspond à un périphérique PWM, et chaque périphérique n'a qu'une puce.

<!-- en PDF p.6 -->

Le paramètre 2, représente la période de sortie de la forme d'onde PWM, l'unité est ns. Le 25000 ns dans l'exemple se convertit à une fréquence de 40KHz. Le paramètre 3 représente la polarité optionnelle du paramètre, qui par défaut est 0. Si vous voulez retourner la polarité, définissez-le à PWM_POLARITY_INVERTED.

<!-- en PDF p.7 -->

## 2. Support de la fonctionnalité {#2-feature-support}

<!-- en PDF p.7 -->

| SoC | Version PWM | Canaux | En continu | Un coup | Capture | Filtre | Contrôle mondial | Produits compensés | Compte | Compteur de fréquence | Sortie IR | Entrée IR | Générateur d'ondes | Comptoir biphasique |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RK3036 | v2 | 4 | Y | Y | Y | N | N | N | N | N | N | N | N | N |
| RK312X/PX3SE | v2 | 4 | Y | Y | Y | N | N | N | N | N | N | N | N | N |
| RK3288 | v2 | 4 | Y | Y | Y | N | N | N | N | N | N | N | N | N |
| RK322X/RK312XH | v2 | 4 | Y | Y | Y | N | N | N | N | N | N | N | N | N |
| RK3308 | v2 | 4 | Y | Y | Y | Y | N | N | N | N | N | Y | N | N |
| RK322XH/RK332X | v2 | 4 | Y | Y | Y | N | N | N | N | N | N | Y | N | N |
| RK3326/PX30 | v2 | 4 | Y | Y | Y | Y | N | N | N | N | N | Y | N | N |
| RK3368/PX5 | v2 | 4 | Y | Y | Y | N | N | N | N | N | N | N | N | N |
| RK3399 | v2 | 4 | Y | Y | Y | N | N | N | N | N | N | N | N | N |
| RK1808 | v2 | 4 | Y | Y | Y | Y | N | N | N | N | N | Y | N | N |
| RV1109/RV1126 | v2 | 4 | Y | Y | Y | Y | N | N | N | N | N | Y | N | N |
| RK356X | v2 | 4 | Y | Y | Y | Y | N | N | N | N | N | Y | N | N |
| RK3588 | v2 | 4 | Y | Y | Y | Y | N | N | N | N | N | Y | N | N |
| RV1103/RV1106 | v3 | 4 | Y | Y | Y | Y | N | Y | Y | N | Y | Y | N | N |
| RK3528 | v3 | 4 | Y | Y | Y | Y | N | Y | Y | N | Y | Y | N | N |
| RK3562 | v3 | 4 | Y | Y | Y | Y | N | Y | Y | N | Y | Y | N | N |
| RK3576 | v4(PWM0) | 2 | Y | Y | Y | Y | Y | Y | N | N | N | Y | N | N |
| RK3576 | v4(PWM1) | 6 | Y | Y | Y | Y | Y | Y | Y | Y | N | N | Y | Y |
| RK3576 | v4(PWM2) | 8 | Y | Y | Y | Y | Y | Y | N | N | Y | Y | N | Y |
| RV1103B | v4(PWM0) | 4 | Y | Y | Y | Y | Y | Y | Y | Y | N | Y | N | N |
| RV1103B | v4(PWM1) | 4 | Y | Y | Y | Y | Y | Y | N | N | N | N | N | N |
| RV1103B | v4(PWM2) | 4 | Y | Y | Y | Y | Y | Y | N | N | N | N | N | N |
| RK3506 | v4(PWM0) | 4 | Y | Y | Y | Y | Y | Y | N | N | N | Y | Y | N |
| RK3506 | v4(PWM1) | 8 | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | N | Y |
| RV1126B | v4(PWM0) | 8 | Y | Y | Y | Y | Y | Y | N | N | N | N | N | Y |
| RV1126B | v4(PWM1) | 4 | Y | Y | Y | Y | Y | Y | Y | Y | N | Y | N | N |
| RV1126B | v4(PWM2) | 8 | Y | Y | Y | Y | Y | Y | N | N | N | N | Y | Y |
| RV1126B | v4(PWM3) | 8 | Y | Y | Y | Y | Y | Y | N | N | N | N | N | Y |

<!-- en PDF p.7 -->

<!-- en PDF p.8 -->

PWM v2 Chaque contrôleur a 4 canaux. Les modes continus, oneshot et capture sont supportés sur n'importe quel canal de chaque contrôleur. Le filtre ne peut être activé que sur un canal par contrôleur à la fois. L'entrée IR est uniquement prise en charge sur le canal 3 de chaque contrôleur. PWM v3 Les nouvelles fonctions de compensation de compteur et de sortie sont prises en charge sur n'importe quel canal de chaque contrôleur. Les autres fonctions sont les mêmes que PWM v2. PWM v4 Le nombre de canaux peut varier entre différents contrôleurs, avec un maximum de 8 canaux pris en charge par un seul contrôleur. Les modes continus, oneshot, capture, contrôle global, offset de sortie et filtre sont pris en charge sur n'importe quel canal de chaque contrôleur. Les fonctions de compteur, de compteur de fréquence, de sortie IR et d'entrée IR sont prises en charge par certains contrôleurs, avec un seul canal d'un seul contrôleur capable de permettre ces fonctions simultanément. Le générateur d'onde est pris en charge par certains contrôleurs, et plusieurs canaux d'un seul contrôleur peuvent activer cette fonction simultanément. Le compteur biphasique est supporté par certains contrôleurs, et plusieurs canaux d'un seul contrôleur peuvent supporter cette fonction. Pour la configuration DTS, vous pouvez vous référer à arch/arm/boot/dts/rk3506g-iotest-pwm-test.dtsi. Seul le nœud PWM correspondant au canal de phase A doit être activé, et le canal de phase B nécessite la configuration IOMUX correspondante.

<!-- en PDF p.8 -->

## 3. Notes concernant la demande {#3-application-notes}

<!-- en PDF p.8 -->

La méthode d'application du noyau PWM et de l'espace utilisateur a été expliquée dans Documentation/devicetree/bindings/pwm/pwm.txt. Cette section est principalement consacrée à l'expansion des fonctionnalités PWM de la plateforme Rockchip.

<!-- en PDF p.8 -->

### 3.1 pilote de noyau {#31-kernel-driver}

<!-- en PDF p.8 -->

Si vous voulez utiliser PWM dans le pilote Kernel, vous pouvez vous référer à la méthode de configuration du pilote rétroéclairage dans le chapitre "Configuration DTS", ajouter l'attribut pwms sous le nœud du pilote, puis obtenir/mettre le périphérique PWM à travers l'interface suivante:

<!-- en PDF p.8 -->

```text
struct pwm_device *pwm_get(struct device *dev, const char *con_id);
void pwm_put(struct pwm_device *pwm);

struct pwm_device *devm_pwm_get(struct device *dev, const char *con_id);
struct pwm_device *devm_fwnode_pwm_get(struct device *dev, struct fwnode_handle *fwnode, const char *con_id);
```

<!-- en PDF p.8 -->

Pour une description détaillée de la mise en œuvre et des fonctions, voir include/linux/pwm.h et drivers/pwm/core.c. Les interfaces fournies par le cadre PWM (extraites de Linux-5.10, toutes les interfaces liées aux pilotes existants ont été supprimées sur Linux-6.1):

<!-- en PDF p.8 -->

```text
/**
 * struct pwm_ops - PWM controller operations
 * @request: optional hook for requesting a PWM
 * @free: optional hook for freeing a PWM
 * @capture: capture and report PWM signal
 * @apply: atomically apply a new PWM config
 * @get_state: get the current PWM state. This function is only
 *         called once per PWM device when the PWM chip is
 *         registered.
 * @get_output_type_supported: get the supported output type of this PWM
 * @owner: helps prevent removal of modules exporting active PWMs
 * @config: configure duty cycles and period length for this PWM
 * @set_polarity: configure the polarity of this PWM
 * @enable: enable PWM output toggling
 * @disable: disable PWM output toggling
 */
struct pwm_ops {
    int (*request)(struct pwm_chip *chip, struct pwm_device *pwm);
    void (*free)(struct pwm_chip *chip, struct pwm_device *pwm);
    int (*capture)(struct pwm_chip *chip, struct pwm_device *pwm,
               struct pwm_capture *result, unsigned long timeout);
    int (*apply)(struct pwm_chip *chip, struct pwm_device *pwm,
             const struct pwm_state *state);
    void (*get_state)(struct pwm_chip *chip, struct pwm_device *pwm,
              struct pwm_state *state);
    int (*get_output_type_supported)(struct pwm_chip *chip,
            struct pwm_device *pwm);
    struct module *owner;

    /* Only used by legacy drivers */
    int (*config)(struct pwm_chip *chip, struct pwm_device *pwm,
              int duty_ns, int period_ns);
    int (*set_polarity)(struct pwm_chip *chip, struct pwm_device *pwm,
                enum pwm_polarity polarity);
    int (*enable)(struct pwm_chip *chip, struct pwm_device *pwm);
    void (*disable)(struct pwm_chip *chip, struct pwm_device *pwm);

    ANDROID_KABI_RESERVE(1);
};
```

<!-- en PDF p.9 -->

Linux-4.4 et au-dessus des noyaux n'implémentent plus d'interfaces telles que config, active et désactive, mais implémente s'applique à la place. L'objectif est d'utiliser la fonction int pwm_apply_state(struct pwm_device *pwm, const struct pwm_state *state) pour modifier atomiquement plusieurs paramètres du périphérique PWM via struct pwm_state .

<!-- en PDF p.9 -->

```text
/*
 * struct pwm_state - state of a PWM channel
 * @period: PWM period (in nanoseconds)
 * @duty_cycle: PWM duty cycle (in nanoseconds)
 * @polarity: PWM polarity
 * @enabled: PWM enabled status
 * @usage_power: If set, the PWM driver is only required to maintain the power
 *               output but has more freedom regarding signal form.
 *               If supported, the signal can be optimized, for example to
 *               improve EMI by phase shifting individual channels.
 */
struct pwm_state {
    u64 period;
    u64 duty_cycle;
    enum pwm_polarity polarity;
#ifdef CONFIG_PWM_ROCKCHIP_ONESHOT
    u64 oneshot_count;
    u32 oneshot_repeat;
    u64 duty_offset;
#endif /* CONFIG_PWM_ROCKCHIP_ONESHOT */
    bool enabled;
    bool usage_power;
};
```

<!-- en PDF p.10 -->

Les fonctions de base de PWM, y compris continues, oneshot et caputure, peuvent être appliquées via l'interface fournie par le cadre PWM. Les fonctions telles que le compteur de fréquence, le compteur et le générateur d'onde supporté par la plateforme Rockchip PWM v4 doivent inclure le fichier d'en-tête include/linux/pwm-rockchip.h à utiliser. Voici une introduction détaillée à chaque fonction et à son application. Vous pouvez également vous référer au pilote de démonstration drivers/pwm/pwm-rockchip-test.c.

<!-- en PDF p.10 -->

#### 3.1.1 Continents {#311-continous}

<!-- en PDF p.10 -->

Le mode de sortie continue prend en charge la sortie continue de la forme d'onde PWM avec un cycle de service spécifié.

<!-- en PDF p.10 -->

```text
pwm_get_state(pdev, &state);
state.period = period;
state.duty_cycle = duty;
state.polarity = polarity;
state.enabled = enable;
pwm_apply_state(pdev, &state);
```

<!-- en PDF p.10 -->

#### 3.1.2 Cap unique {#312-oneshot}

<!-- en PDF p.10 -->

Le mode de sortie unique prend en charge la sortie d'un nombre spécifié de formes d'onde PWM. La configuration CONFIG_PWM_ROCKCHIP_ONESHOT doit être activée dans le noyau.

<!-- en PDF p.10 -->

```text
pwm_get_state(pdev, &state);
state.period = period;
state.duty_cycle = duty;
state.duty_offset = duty_offset;
state.polarity = polarity;
state.oneshot_count = rpt_first;
state.oneshot_repeat = rpt_second;
pwm_apply_state(pdev, &state);
```

<!-- en PDF p.10 -->

oneshot_count représente le nombre de formes d'onde produites avec un cycle de travail spécifié. La limite supérieure du nombre de formes d'onde a été étendue sur PWM v4. Le nombre réel de formes d'onde de sortie est oneshot_repeat * oneshot_count. Le mode Oneshot générera une interruption après la sortie. Les utilisateurs peuvent ajouter la logique correspondante à la fonction de traitement drivers/pwm/pwm-rockchip-irq-callbacks.h au besoin :

<!-- en PDF p.10 -->

```text
static void rockchip_pwm_oneshot_callback(struct pwm_device *pwm, struct pwm_state *state)
{
    /*
     * If you want to enable oneshot mode again, config and call
     * pwm_apply_state().
     *
     * struct pwm_state new_state;
     *
     * pwm_get_state(pwm, &new_state);
     * new_state.enabled = true;
     * ......
     * pwm_apply_state(pwm, &new_state);
     *
     */
}
```

<!-- en PDF p.11 -->

#### 3.1.3 Capture {#313-capture}

<!-- en PDF p.11 -->

Le mode de capture d'entrée permet de calculer la durée des niveaux élevés et faibles de la forme d'onde d'entrée.

<!-- en PDF p.11 -->

```text
pwm_capture(pdev, &cap_res, timeout_ms);
```

<!-- en PDF p.11 -->

Retourner le résultat calculé cap_res après timeout_ms:

<!-- en PDF p.11 -->

```text
/**
 * struct pwm_capture - PWM capture data
 * @period: period of the PWM signal (in nanoseconds)
 * @duty_cycle: duty cycle of the PWM signal (in nanoseconds)
 */
struct pwm_capture {
    unsigned int period;
    unsigned int duty_cycle;
};
```

<!-- en PDF p.11 -->

#### 3.1.4 Filtre {#314-filter}

<!-- en PDF p.11 -->

La configuration du filtre d'entrée doit être utilisée conjointement avec le compteur d'entrée/IR/biphasique, qui peut filtrer le bruit dans la forme d'onde d'entrée inférieure à la largeur de la fenêtre du filtre.

<!-- en PDF p.11 -->

```text
rockchip_pwm_set_filter(pdev, filter_window_ns);
```

<!-- en PDF p.11 -->

filter_window_ns est la largeur de la fenêtre du filtre.

<!-- en PDF p.11 -->

#### 3.1.5 Contrôle mondial {#315-global-control}

<!-- en PDF p.11 -->

Le mode de commande global prend en charge la mise à jour synchrone des configurations multicanaux. Combiné avec le mode continu/oneshot, il peut réaliser la synchronisation de sortie, la sortie complémentaire et d'autres fonctions.

<!-- en PDF p.11 -->

```text
// join the global control group
rockchip_pwm_global_ctrl(pdev0, PWM_GLOBAL_CTRL_JOIN);
rockchip_pwm_global_ctrl(pdev1, PWM_GLOBAL_CTRL_JOIN);
rockchip_pwm_global_ctrl(pdev2, PWM_GLOBAL_CTRL_JOIN);
// assign one channel to obtain the permission of global control
rockchip_pwm_global_ctrl(pdev0, PWM_GLOBAL_CTRL_GRANT);
// use pwm_apply_state() to update configurations for each channel
......
// update the configs for all channels in group
rockchip_pwm_global_ctrl(pdev0, PWM_GLOBAL_CTRL_UPDATE);
// enable all channels in group
rockchip_pwm_global_ctrl(pdev0, PWM_GLOBAL_CTRL_ENABLE);
// reclaim the permission of global control
rockchip_pwm_global_ctrl(pdev0, PWM_GLOBAL_CTRL_RECLAIM);
// exit the global control group
rockchip_pwm_global_ctrl(pdev0, PWM_GLOBAL_CTRL_EXIT);
rockchip_pwm_global_ctrl(pdev1, PWM_GLOBAL_CTRL_EXIT);
rockchip_pwm_global_ctrl(pdev2, PWM_GLOBAL_CTRL_EXIT);
```

<!-- en PDF p.11 -->

Description de chaque commande en mode de contrôle global:

<!-- en PDF p.11 -->

```text
/**
 * enum rockchip_pwm_global_ctrl_cmd - commands for pwm global ctrl
 * @PWM_GLOBAL_CTRL_JOIN: join the global control group
 * @PWM_GLOBAL_CTRL_EXIT: exit the global control group
 * @PWM_GLOBAL_CTRL_GRANT: obtian the permission of global control
 * @PWM_GLOBAL_CTRL_RECLAIM: reclaim the permission of global control
 * @PWM_GLOBAL_CTRL_UPDATE: update the configs for all channels in group
 * @PWM_GLOBAL_CTRL_ENABLE: enable all channels in group
 * @PWM_GLOBAL_CTRL_DISABLE: disable all channels in group
 */
enum rockchip_pwm_global_ctrl_cmd {
    PWM_GLOBAL_CTRL_JOIN,
    PWM_GLOBAL_CTRL_EXIT,
    PWM_GLOBAL_CTRL_GRANT,
    PWM_GLOBAL_CTRL_RECLAIM,
    PWM_GLOBAL_CTRL_UPDATE,
    PWM_GLOBAL_CTRL_ENABLE,
    PWM_GLOBAL_CTRL_DISABLE,
};
```

<!-- en PDF p.12 -->

#### 3.1.6 Dépassement des produits {#316-output-offset}

<!-- en PDF p.12 -->

Le mode offset de sortie prend en charge le décalage de la forme d'onde de sortie PWM pour un temps donné. Il est habituellement utilisé en mode oneshot en combinaison avec le contrôle global. Il correspond au paramètre offset de service dans la structure pwm_state. Vous pouvez vous référer à la description du mode oneshot.

<!-- en PDF p.12 -->

#### 3.1.7 Compteur {#317-counter}

<!-- en PDF p.12 -->

Le mode de comptage d'entrée prend en charge le nombre de formes d'onde d'entrée.

<!-- en PDF p.12 -->

```text
rockchip_pwm_set_counter(pdev, PWM_COUNTER_INPUT_FROM_IO, true);
msleep(timeout_ms);
rockchip_pwm_set_counter(pdev, 0, false);
rockchip_pwm_get_counter_result(pdev, &counter_res, true);
```

<!-- en PDF p.12 -->

Fermez le compteur après timeout_ms et obtenez le résultat de comptage counter_res.

<!-- en PDF p.12 -->

#### 3.1.8 Compteur de fréquence {#318-frequency-meter}

<!-- en PDF p.12 -->

Le mode compteur de fréquence permet de calculer la fréquence de la forme d'onde d'entrée.

<!-- en PDF p.12 -->

```text
rockchip_pwm_set_freq_meter(pdev, timeout_ms, PWM_COUNTER_INPUT_FROM_IO, &freq_hz);
```

<!-- en PDF p.12 -->

Renvoie le résultat calculé freq_hz après timeout_ms.

<!-- en PDF p.12 -->

#### 3.1.9 Sortie IR {#319-ir-output}

<!-- en PDF p.12 -->

Le mode de sortie infrarouge prend en charge la sortie de formes d'onde infrarouges au format NEC. Dans le noyau, vous devez activer les configurations CONFIG_RC_CORE et CONFIG_LIRC. Le premier permet la prise en charge du cadre pour les appareils RC, tandis que le second fournit une interface utilisateur-espace pour les appareils RC.

<!-- en PDF p.12 -->

```text
#include <stdio.h>
#include <unistd.h>
#include <fcntl.h>
#include <string.h>
#include <stdlib.h>
#include <sys/ioctl.h>
#include <sys/mman.h>
int main(int argc, char **argv)
{
    int fp = 0;
    int len = 0;
    int buf[7] = {0};
    char name[32];
    if (argc != 2) {
        printf("Usage: ./rc_tx_test 0/1/2/...\n");
        return -1;
    }
    sprintf(name, "/dev/lirc%s", argv[1]);
    fp = open(name, O_RDWR);
    if (fp < 0)
    {
        printf("Error : Can not open lirc device\n");
        return -1;
    }
    buf[0] = 0x2328;
    buf[1] = 0x1194;
    buf[2] = 0x08ca;
    buf[3] = 0x0230;
    buf[4] = 0x0230;
    buf[5] = 0x069a;
    buf[6] = 0xf00f0ff0;
    len = write(fp, (char *)buf, sizeof(buf));
    if (len < 0)
    {
        printf("Error : Can not write to lirc device\n");
        return -1;
    }
    close(fp);
    printf("Exit ir tx test\n");
    return 0;
}
```

<!-- en PDF p.13 -->

Pour des informations détaillées sur les appareils RC et leurs interfaces utilisateur-espace, veuillez vous référer aux documents situés dans le répertoire "Documentation/userspace-api/media/rc/". Selon les instructions du document "Documentation/userspace-api/media/rc/lirc-write.rst", le tampon écrit doit être une séquence impulsion/espace. Cependant, la plateforme Rockchip prend en charge une méthode de configuration plus simple qui ne nécessite que 7 paramètres. Pour plus de détails, veuillez consulter les commentaires dans le fichier pilote "drivers/pwm/pwm-rockchip.c".

<!-- en PDF p.13 -->

```text
static int rockchip_pwm_ir_transmit_v4(struct pwm_chip *chip, unsigned int *txbuf, unsigned int count)
{
......
    /*
     * Each value in the txbuf[] is in microseconds(us).
     * txbuf[0]: the low duration of NEC leader code.
     * txbuf[1]: the high duration of NEC leader code.
     * txbuf[2]: the high duration of NEC repeat code.
     * txbuf[3]: the low duration of NEC logic '0' and '1'.
     * txbuf[4]: the high duration of NEC logic '0'.
     * txbuf[5]: the high duration of NEC logic '1'.
     * txbuf[6]:
     * For 8-bit address code:
     *   bit[31:24]             bit[23:16]    bit[15:8]              bit[7:0]
     *   command inverted code  command code  address inverted code  address code
     *
     * For 16-bit address code:
     *   bit[31:24]             bit[23:16]    bit[15:8]              bit[7:0]
     *   command inverted code  command code  address code bit[15:8] address code bit[7:0]
     */
    preload = txbuf[0] << IR_TRANS_OUT_LOW_PRELOAD_SHIFT |
          txbuf[1] << IR_TRANS_OUT_HIGH_PRELOAD_SHIFT;
    spreload = txbuf[2] << IR_TRANS_OUT_HIGH_SIMPLE_PRELOAD_SHIFT;
    low_period = txbuf[3] << IR_TRANS_OUT_DATA_LOW_PERIOD_SHIFT;
    high_period = txbuf[4] << IR_TRANS_OUT_HIGH_PERIOD_FOR_ZERO_SHIFT |
              txbuf[5] << IR_TRANS_OUT_HIGH_PERIOD_FOR_ONE_SHIFT;
    tx_value = txbuf[6] << IR_TRANS_OUT_VALUE_SHIFT;
......
}
```

<!-- en PDF p.14 -->

#### 3.1.10 Entrée IR {#3110-ir-input}

<!-- en PDF p.14 -->

Pour plus de détails, veuillez vous référer au document "Rockchip_Developer_Guide_PWM_IR_CN". Le pilote du noyau correspondant est driver/input/remotectl/rockchip_pwm_remotectl.c.

<!-- en PDF p.14 -->

#### 3.1.11 Générateur d ' ondes {#3111-wave-generator}

<!-- en PDF p.14 -->

Le mode générateur de forme d'onde supporte la sortie de formes d'onde spécifiées selon la configuration dans la table d'onde.

<!-- en PDF p.14 -->

```text
// setup the duty table
for (i = 0; i < PWM_TABLE_MAX; i++)
    table[i] = i * PWM_WAVE_STEP;
duty_table.table = table;
duty_table.offset = (channel_id % 3) * PWM_TABLE_MAX;
duty_table.len = PWM_TABLE_MAX;

// setup the repeat time for each parameter in table
wave_config.rpt = PWM_WAVE_RPT;

// setup the clk rate
wave_config.clk_rate = 400000;

// If duty_en is true, the wave will get duty config from table each PWM_WAVE_RPT period, and the same to period_en
wave_config.duty_table = &duty_table;
wave_config.period_table = NULL;
wave_config.enable = enable;
wave_config.duty_en = true;
wave_config.period_en = false;

// setup the width_mode and update_mode
wave_config.width_mode = PWM_WIDTH_MODE;
wave_config.update_mode = PWM_WAVE_INCREASING_THEN_DECREASING;

// setup the start and end index in duty/period table
wave_config.duty_max = (channel_id % 3 + 1) * PWM_TABLE_MAX - 1;
wave_config.duty_min = (channel_id % 3) * PWM_TABLE_MAX;
wave_config.period_max = 0;
wave_config.period_min = 0;
wave_config.offset = 0;

// setup the middle index to change table config in interrupt if needed.
wave_config.middle = PWM_TABLE_MAX / 2;
rockchip_pwm_set_wave(pdev, &wave_config);

// enable the continous mode
pwm_get_state(pdev, &state);
state.period = period;
state.duty_cycle = duty;
state.polarity = polarity;
state.enabled = enable;
pwm_apply_state(pdev, &state);
```

<!-- en PDF p.15 -->

La configuration et la description du mode onde sont les suivantes:

<!-- en PDF p.15 -->

```text
/**
 * enum rockchip_pwm_wave_table_width_mode - element width of pwm wave table
 * @PWM_WAVE_TABLE_8BITS_WIDTH: each element in table is 8bits
 * @PWM_WAVE_TABLE_16BITS_WIDTH: each element in table is 16bits
 */
enum rockchip_pwm_wave_table_width_mode {
    PWM_WAVE_TABLE_8BITS_WIDTH,
    PWM_WAVE_TABLE_16BITS_WIDTH,
};

/**
 * enum rockchip_pwm_wave_update_mode - update mode of wave generator
 * @PWM_WAVE_INCREASING:
 *     The wave table address will wrap back to minimum address when increase to
 *     maximum and then increase again.
 * @PWM_WAVE_INCREASING_THEN_DECREASING:
 *     The wave table address will change to decreasing when increasing to the maximum
 *     address. it will return to increasing when decrease to the minimum value.
 */
enum rockchip_pwm_wave_update_mode {
    PWM_WAVE_INCREASING,
    PWM_WAVE_INCREASING_THEN_DECREASING,
};

/**
 * struct rockchip_pwm_wave_config - wave generator config object
 * @duty_table: the wave table config of duty
 * @period_table: the wave table config of period
 * @enable: enable or disable wave generator
 * @duty_en: to update duty by duty table or not
 * @period_en: to update period by period table or not
 * @clk_rate: the dclk rate in wave generator mode
 * @rpt: the number of repeated effective periods
 * @width_mode: the width mode of wave table
 * @update_mode: the update mode of wave generator
 * @duty_max: the maximum address of duty table
 * @duty_min: the minimum address of duty table
 * @period_max: the maximum address of period table
 * @period_min: the minimum address of period table
 * @offset: the initial offset address of duty and period
 * @middle: the middle address of duty and period
 * @max_hold: the time to stop at maximum address
 * @min_hold: the time to stop at minimum address
 * @middle_hold: the time to stop at middle address
 */
struct rockchip_pwm_wave_config {
    struct rockchip_pwm_wave_table *duty_table;
    struct rockchip_pwm_wave_table *period_table;
    bool enable;
    bool duty_en;
    bool period_en;
    unsigned long clk_rate;
    u16 rpt;
    u32 width_mode;
    u32 update_mode;
    u32 duty_max;
    u32 duty_min;
    u32 period_max;
    u32 period_min;
    u32 offset;
    u32 middle;
    u32 max_hold;
    u32 min_hold;
    u32 middle_hold;
};
```

<!-- en PDF p.16 -->

PWM v4 a 768 * 8bit d'espace en mode générateur d'ondes pour stocker la configuration de service/période. Après s'être allumé duty_en/period_en , de nouvelles données seront récupérées de la duty_min + décalé/ period_min + indice de décalage en duty_table/period_table chaque cycle rpt. Valeur de configuration (unité: ns) jusqu'à duty_max/period_max - Oui. Ensuite, il va rentrer dans le prochain cycle selon update_mode - Oui. Si c'est le mode oneshot, il s'arrêtera après oneshot_repeat cycles, tandis que le mode continu continuera à sortir jusqu'à ce qu'il s'arrête manuellement. Prise en charge des vagues width_mode changement (768 * 8bit et 384 * 16bit). Sous le même temps de travail dclk, le mode 16bit supportera une configuration plus grande de service/période. Les interruptions seront générées aux index moyens et max configurés. Les utilisateurs peuvent ajouter la logique correspondante à la drivers/pwm/pwm-rockchip-irq-callbacks.h interrompre la fonction de manipulation au besoin:

<!-- en PDF p.16 -->

```text
static void rockchip_pwm_wave_middle_callback(struct pwm_device *pwm)
{
    /*
     * If you want to update the configuration of wave table, set
     * struct rockchip_pwm_wave_table and call rockchip_pwm_set_wave().
     *
     * struct rockchip_pwm_wave_config wave_config;
     * struct rockchip_pwm_wave_table duty_table;
     *
     * //fill the duty table
     * ......
     * wave_config.duty_table = &duty_table;
     * wave_config.enable = true;
     * rockchip_pwm_set_wave(pwm, &wave_config);
     *
     */
}

static void rockchip_pwm_wave_max_callback(struct pwm_device *pwm)
{
    /*
     * If you want to update the configuration of wave table, set
     * struct rockchip_pwm_wave_table and call rockchip_pwm_set_wave().
     *
     * struct rockchip_pwm_wave_config wave_config;
     * struct rockchip_pwm_wave_table duty_table;
     *
     * //fill the duty table
     * ......
     * wave_config.duty_table = &duty_table;
     * wave_config.enable = true;
     * rockchip_pwm_set_wave(pwm, &wave_config);
     *
     */
}
```

<!-- en PDF p.17 -->

#### 3.1.12 Compteur biphasique {#3112-biphasic-counter}

<!-- en PDF p.17 -->

Le mode compteur bidirectionnel prend en charge cinq modes de comptage mode0-mode4 (voir la description du chapitre PWM dans le TRM pour plus de détails). Mode0 peut être utilisé comme compteur et compteur de freqency ci-dessus.

<!-- en PDF p.17 -->

```text
biphasic_config.enable = true;
biphasic_config.is_continuous = false;
biphasic_config.mode = biphasic_mode;
biphasic_config.delay_ms = timeout_ms;
rockchip_pwm_set_biphasic(pdev, &biphasic_config, &biphasic_res);
```

<!-- en PDF p.17 -->

Les paramètres de biphasic_config sont décrits comme suit:

<!-- en PDF p.17 -->

```text
/**
 * struct rockchip_pwm_biphasic_config - biphasic counter config object
 * @enable: enable: enable or disable biphasic counter
 * @is_continuous: biphascic counter will not stop at the end of timer in continuous mode
 * @mode: the mode of biphasic counter
 * @delay_ms: time to wait, in milliseconds, before getting biphasic counter result
 */
struct rockchip_pwm_biphasic_config {
    bool enable;
    bool is_continuous;
    u8 mode;
    u32 delay_ms;
};
```

<!-- en PDF p.17 -->

En mode non continu, le résultat de comptage biphasic_res est retourné après timeout_ms. En mode continu, le comptage se poursuivra jusqu'à l'arrêt manuel, et les résultats de comptage peuvent être obtenus en temps réel par l'intermédiaire de l'int rockchip_pwm_get_biphasic_result(struct pwm_device *pwm, non signé long *biphasic_res) . description du mode de compteur biphasique:

<!-- en PDF p.17 -->

```text
/**
 * enum rockchip_pwm_biphasic_mode - mode of biphasic counter
 * @PWM_BIPHASIC_COUNTER_MODE0: single phase increase mode with A-phase
 * @PWM_BIPHASIC_COUNTER_MODE1: single phase increase/decrease mode with A-phase
 * @PWM_BIPHASIC_COUNTER_MODE2: dual phase with A/B-phase mode
 * @PWM_BIPHASIC_COUNTER_MODE3: dual phase with A/B-phase 2 times frequency mode
 * @PWM_BIPHASIC_COUNTER_MODE4: dual phase with A/B-phase 4 times frequency mode
 */
enum rockchip_pwm_biphasic_mode {
    PWM_BIPHASIC_COUNTER_MODE0,
    PWM_BIPHASIC_COUNTER_MODE1,
    PWM_BIPHASIC_COUNTER_MODE2,
    PWM_BIPHASIC_COUNTER_MODE3,
    PWM_BIPHASIC_COUNTER_MODE4,
    PWM_BIPHASIC_COUNTER_MODE0_FREQ,
};
```

<!-- en PDF p.17 -->

PWM_BIPHASIC_COUNTER_MODE0 est équivalent à la fonction de compteur, et PWM_BIPHASIC_COUNTER_MODE0_FREQ est équivalent à la fonction de compteur de fréquence.

<!-- en PDF p.17 -->

### 3.2 Espace utilisateur {#32-user-space}

<!-- en PDF p.17 -->

Le framework PWM fournit une interface de calque utilisateur dans le répertoire /sys/class/pwm/. Pour plus de détails, voir drivers/pwm/sysfs.c. Après que le pilote PWM a été chargé avec succès, le répertoire pwmchipX sera généré sous ce répertoire, comme pwmchip0, pwmchip1, etc., ici Le X n'a rien à voir avec le contrôleur ou l'ID du canal du PWM, mais il est uniquement lié à la séquence de sonde du périphérique PWM.

<!-- en PDF p.18 -->

```text
root@linaro-alip:/# cat /sys/class/pwm/pwmchip0/
device/    export     npwm       power/     subsystem/ uevent     unexport
```

<!-- en PDF p.18 -->

L'écriture de Y dans le nœud d'exportation générera un répertoire pwmY dans le répertoire courant. Puisque chaque périphérique PWM sur la plateforme Rockchip n'a qu'une puce, la valeur Y ne peut être que 0. Inversement, l'écriture de Y dans le noeud non-export supprimera le répertoire pwmY. Il y a les nœuds suivants dans le répertoire pwmY : activer : Écriture 1 active PWM, écriture 0 désactive PWM ; polarité : Il y a deux options de paramètre : normal ou inversé, correspondant à la configuration de polarité PWM PWM_POLARITY_NORMAL/PWM_POLARITY_INVERSED ; duty_cycle : En mode normal, elle représente la durée du niveau élevé dans un cycle (unité : ns). En mode inversé, il représente la durée du niveau bas en un cycle (unité: ns); période: représente la période de la forme d'onde PWM (unité: ns); oneshot_count: CONFIG_PWM_ROCKCHIP_ONESHOT doit être activé, indiquant le nombre de formes d'onde PWM en mode oneshot; oneshot_repeat: CONFIG_PWM_ROCKCHIP_ONESHOT doit être activé et est supporté uniquement par PWM v4. Il indique le nombre de fois que le mode oneshot est répété. Le nombre final de formes d'onde de sortie est oneshot_repeat * oneshot_count; duty_offset: CONFIG_PWM_ROCKCHIP_ONESHOT doit être activé, indiquant le temps de décalage de la forme d'onde de sortie PWM (unité: ns); capture: Activer le mode de capture pour obtenir la durée des niveaux élevés et bas de la forme d'onde d'entrée (unité: ns).

<!-- en PDF p.18 -->

#### 3.2.1 Continu {#321-continous}

<!-- en PDF p.18 -->

```text
cd /sys/class/pwm/pwmchip0/
echo 0 > export
cd pwm0
echo 10000 > period
echo 5000 > duty_cycle
echo normal > polarity
echo 1 > enable
```

<!-- en PDF p.18 -->

#### 3.2.2 Cap unique {#322-oneshot}

<!-- en PDF p.18 -->

```text
cd /sys/class/pwm/pwmchip0/
echo 0 > export
cd pwm0
echo 10000 > period
echo 5000 > duty_cycle
echo 1000 > duty_offset
echo normal > polarity
echo 100 > oneshot_count
echo 10 > oneshot_repeat
echo 1 > enable
```

<!-- en PDF p.18 -->

#### 3.2.3 Capture {#323-capture}

<!-- en PDF p.18 -->

```text
cd /sys/class/pwm/pwmchip0/
echo 0 > export
cd pwm0
cat capture
```

<!-- en PDF p.19 -->

## 4. FAQ {#4-faq}

<!-- en PDF p.19 -->

### 4.1 Connexion de PWM entre U-Boot et noyau {#41-connection-of-pwm-between-u-boot-and-kernel}

<!-- en PDF p.19 -->

Si U-Boot a la fonction de régulation de tension PWM, le PWM fonctionne toujours au stade du noyau, le nombre de gating d'horloge PWM doit être ajusté pour être cohérent avec l'état actuel PWM en fonction de l'état matériel actuel du PWM. Sinon, le pilote d'horloge peut trouver que l'horloge PWM inutilisée, l'éteindre, ce qui a causé le fonctionnement du PWM. Le correctif ci-dessus a été modifié pour assurer le pilote PWM: drivers/pwm/pwm-rockchip.c , mis à jour aux points de soumission suivants:

<!-- en PDF p.19 -->

1. noyau-4.4: commit e6f2796ef5b660a70102c02d6c15f65ff8701d76

<!-- en PDF p.19 -->

2. kernel-3.10: commit 5a3d9257d5e379391eb02457ccd70f28a8fb188b La fréquence de la source d'horloge utilisée par U-Boot et le noyau PWM est différente, ce qui entraînera également un changement de direction au milieu, ce qui peut entraîner un changement du cycle de travail du PWM, et des accidents similaires causés par une régulation insuffisante de la tension du PWM se produiront. Conformément à la source de l'horloge ou de l'horloge du noyau. Assurez-vous que l'horloge source et la fréquence d'horloge source de U-Boot PWM sont compatibles avec le noyau. Les incohérences dans la polarité et le cycle configurés par U-Boot et le noyau peuvent également conduire à un changement de l'état intermédiaire, ce qui peut entraîner des changements pour le cycle de travail PWM, et des problèmes de machine morte comme un manque de contrôle de tension PWM, donc maintenir le démarrage U- compatible avec la polarité et le cycle du noyau.

<!-- en PDF p.19 -->

### 4.2 Épingle PWM État PULL en tant que régulateur PWM {#42-pwm-pin-pull-state-as-pwm-regulator}

<!-- en PDF p.19 -->

Lorsque le périphérique redémarre, les registres du GRF ne peuvent pas se réinitialiser (deuxième réinitialisation globale), mais le contrôleur PWM réinitialise, ce qui fait de la broche PWM un état d'entrée. Cela changera la tension par défaut du régulateur PWM après le redémarrage en réinitialisant l'état de traction de la broche PWM. Par conséquent, la broche PWM doit être configurée comme l'état par défaut (pull-up ou pull-down) dans le noyau, qui ne peut être configuré comme "none". Cette configuration doit seulement être modifiée lorsque le PWM est utilisé comme régulateur de tension, car les autres fonctions peuvent être ignorées. Confirmez la traction par défaut de cette broche PWM à travers le schéma matérielle. Par exemple, la carte d'excavatrice RK3399 PWM2 est utilisée comme fonction de régulation de tension, et la broche PWM2 se trouve sur le schéma : GPIO1_C3/PWM2_d , où "d" signifie vers le bas pour le tirage par défaut; si "u" signifie vers le haut pour le tirage par défaut.

<!-- en PDF p.19 -->

![Figure PDF originale en anglais — p.19](/docs/rockchip-linux-pwm/assets/en-p019-figure-01.webp)

Étiquettes schématiques et nettes lisibles (le blanc signifie qu'aucune étiquette nette dans la figure) :

| Pin/fonction | Balle | Montant net |
| --- | --- | --- |
| GPIO1_C0/SPI3_TXD/I2C0_SCL_u | N30 | I2C_SCL_PMIC |
| GPIO1_C1/SPI3_CLK_d | M27 | CPU_B_SLEEP |
| GPIO1_C2/SPI3_CSn0_u | N31 | Motor_PWR |
| GPIO1_C3/PWM2_d | M28 | LOG_DVS_PWM |
| GPIO1_C4/I2C8_SDA_u | M29 | TOUCH_INT_L |
| GPIO1_C5/I2C8_SCL_u | M30 | PMIC_INT_L |
| GPIO1_C6/TCPD_VBUS_SOURCE0_d | L25 | GSENSOR_INT_L |
| GPIO1_C7/TCPD_VBUS_SOURCE1_d | M31 | DC_DET_H |
| GPIO1_D0/TCPD_VBUS_SOURCE2_d | L26 | GYR_INT_L |
| DFT_JTAG_TMS_u | AA24 |  |
| DFT_JTAG_TRSTn_d | AB24 |  |
| PMUIO2_VDDPST | N23 | VCC_1V5 |
| PMUIO2_VDD | P23 | VCC_3V0 |

* Figure PDF originale anglaise — p.19*

<!-- en PDF p.19 -->

Définir la pinctrl vers le bas de PWM en dtsi:

<!-- en PDF p.20 -->

```text
pwm2_pin_pull_down: pwm2-pin-pull-down {
    rockchip,pins =
        <1 19 RK_FUNC_1 &pcfg_pull_down>;
};
```

<!-- en PDF p.20 -->

Supprimez la configuration pinctrl à dts :

<!-- en PDF p.20 -->

```text
&pwm2 {
    status = "okay";
    pinctrl-names = "active";
    pinctrl-0 = <&pwm2_pin_pull_down>;
};
```

<!-- en PDF p.20 -->

### 4.3 Oscilloscope ne peut pas détecter la forme d'onde de la MFP {#43-oscilloscope-cannot-detect-pwm-waveform}

<!-- en PDF p.20 -->

Si l'oscilloscope ne peut pas obtenir la forme d'onde, confirmez la méthode suivante : Vérifiez d'abord si la valeur du registre de compteur PWM change. S'il y a un changement, il indique que le PWM fonctionne. (Notez que si vous utilisez la commande io pour lire les registres PWM, il faut désactiver le gating de pclk pour RK3328 et les puces plus tard, vous pouvez les trouver dans la table de documentation du produit, parce que ces puces PWM pclk et l'horloge de travail sont séparées); si la valeur de ce registre n'a pas changé, cela signifie que le PWM est irrégulier. Généralement, ces exceptions sont divisées en cas suivants :

<!-- en PDF p.20 -->

1. Erreur d'horloge

<!-- en PDF p.20 -->

2. Le problème de configuration du registre du MFP lui-même, le MFP n'est pas activé ou la valeur du compte de droits est supérieure à la période, etc.;

<!-- en PDF p.20 -->

3. RK3368 doit également configurer bit12 du registre GRF_SOC_CON15 dans GRF à 1. Si la valeur de lecture du registre de compteur de MFP change, cela signifie que le MFP fonctionne, mais le signal ne peut toujours pas être mesuré. Il devrait y avoir un problème avec la pinctrl:

<!-- en PDF p.20 -->

1. Erreur iomux.

<!-- en PDF p.20 -->

2. la configuration io-domaine est incorrecte;

<!-- en PDF p.20 -->

3. Interféré par le matériel;

Note éditoriale : Y signifie supporté et N non supporté dans la table des fonctionnalités. La source utilise à la fois PWM_POLARITY_INVERTED et PWM_POLARITY_INVERSED et écrit le chemin du pilote IR comme driver/input/remotectl/rockchip_pwm_remotectl.c. Ces identifiants de source sont conservés; vérifiez les en-têtes et répertoires BSP réels avant d'utiliser. Le support de la puce/du noyau n'établit pas l'exposition de la broche de carte ni l'adaptation complète.

{% endraw %}
