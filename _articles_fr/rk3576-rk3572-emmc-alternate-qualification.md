---
title: Une eMMC de 64 Go validée sur RK3576 l’est-elle aussi sur RK3572 ?
description: Deux eMMC 5.1 de 64 Go en boîtier de 11,5 × 13 mm ont des statuts inversés selon le SoC. Vérifiez les références, identifiez le composant sous Linux et comparez la taille de l’image à la capacité disponible.
excerpt: Deux eMMC 5.1 de 64 Go en boîtier de 11,5 × 13 mm ont des statuts inversés selon le SoC. Vérifiez les références, identifiez le composant sous Linux et comparez la taille de l’image à la capacité disponible.
translation_key: rk3576-rk3572-emmc-alternate-qualification
slug: rk3576-rk3572-emmc-alternate-qualification
lang: fr
date: '2026-12-30'
author: ArmSoM Editorial
category: storage
products:
- CM5
tags:
- RK3576
- RK3572
- eMMC
- AVL
- Linux
- BOM
image: /assets/fae-engineering-20261230/rk3576-rk3572-emmc-alternate-qualification-en.webp
social_image: /assets/fae-engineering-20261230/rk3576-rk3572-emmc-alternate-qualification-en.webp
social_image_alt: La référence HIKSEMI est classée T/A sur RK3576 et S/A sur RK3572. La référence GRSILICAN présente les statuts inverses.
---

**Non. En passant du RK3576 au RK3572, recherchez la référence complète dans la colonne RK3572.** Si le statut passe de T/A à S/A, il reste à vérifier la compatibilité avec la plateforme cible avant la mise en série. Un seul démarrage réussi sur un prototype ne suffit pas.

La [documentation matérielle](https://docs.armsom.org/armsom-cm5) du [module ArmSoM CM5](https://www.armsom.org/cm5) mentionne une configuration avec RK3576 et 64 Go d’eMMC intégrée. Pour un module assemblé, vérifiez les changements de composants avec le fournisseur à partir de la référence du module, de la révision de la carte et du lot. Nous examinons ici la nomenclature (BOM) d’une carte RK3572 sur mesure à partir du dossier d’un projet RK3576. Les deux références servent d’exemples et ne renseignent pas sur les composants montés sur le CM5. Aucune reprise de soudure sur le module n’est nécessaire.

## Pourquoi deux composants aux mêmes caractéristiques nécessitent-ils deux décisions ?

Deux lignes consécutives de la liste des composants approuvés par Rockchip (AVL), page 19, indiquent 64 GB, 3D TLC, eMMC 5.1 et un boîtier de 11,5 × 13 mm. Recopiez la référence de commande complète du devis, suffixes compris, dans la fiche de contrôle.

- **A** désigne la référence HIKSEMI `HSEMSDY9S2B64G`.
- **B** désigne la référence GRSILICAN `SCEMMC064GYW96`.

| Réf. | RK3576 | RK3572 |
|---|---|---|
| A | T/A | S/A |
| B | S/A | T/A |

![La référence HIKSEMI est classée T/A sur RK3576 et S/A sur RK3572. La référence GRSILICAN présente les statuts inverses.](/assets/fae-engineering-20261230/rk3576-rk3572-emmc-alternate-qualification-en.webp)

*Repérez la ligne de la référence complète, puis lisez la colonne du SoC cible. La capacité nominale, la version de l’interface et les dimensions du boîtier sont identiques.*

Selon la légende de la page 2, **T/A** signifie que le composant a passé les essais complets sur cette plateforme et qu’il est prêt pour la série. **S/A** indique que les échantillons ont passé les essais de fiabilité. La compatibilité avec la plateforme reste à vérifier. Le symbole **√** désigne une production en série déjà engagée. S/A ne signale donc pas à lui seul un échec aux essais.

Pour conserver A, désignez la personne chargée d’obtenir le rapport de compatibilité RK3572 et précisez la révision de carte et le micrologiciel de démarrage couverts. Si le calendrier est serré, commencez les essais sur la carte cible avec B. Dans les deux cas, contrôlez le brochage des billes, les alimentations et les chronogrammes. Comparez [l’alimentation et le routage eMMC du RK3576](/fr/articles/rk3576-emmc-hardware-design/) à [la conception du stockage et du démarrage du RK3572](/fr/articles/rk3572-storage-boot-design/) et consignez les écarts.

## Quel périphérique examinez-vous sur le prototype ?

Ces contrôles en lecture seule supposent Linux 6.1 avec sysfs, Bash, util-linux et GNU coreutils. Utilisez [lsblk](https://man7.org/linux/man-pages/man8/lsblk.8.html) pour recenser les périphériques bloc et [findmnt](https://man7.org/linux/man-pages/man8/findmnt.8.html) pour identifier la source du système de fichiers racine.

```bash
uname -r
lsblk -b -o NAME,TYPE,SIZE,MOUNTPOINT
findmnt -n -o SOURCE --target /
```

Si la racine réside sur une carte SD, un SSD NVMe ou un périphérique logique, notez-le séparément. Le montage sur `/` indique la source de la racine en cours. Pour savoir d’où provient le chargeur de démarrage, consultez aussi le journal de démarrage sur le port série. L’eMMC intégrée ne porte pas systématiquement le nom `mmcblk0`.

```bash
for dev in /sys/block/mmcblk*; do
    id=${dev##*/mmcblk}
    case "$id" in ''|*[!0-9]*) continue ;; esac
    card="$dev/device"
    [ "$(cat "$card/type" 2>/dev/null)" = MMC ] || continue
    printf '%s\n' "${dev##*/}"
    for key in name manfid oemid; do
        value=$(cat "$card/$key" 2>/dev/null) || value='?'
        printf '  %s=%s\n' "$key" "$value"
    done
done
```

La boucle conserve seulement les noms composés de `mmcblk` suivi de chiffres et écarte les cartes SD, les partitions, `boot0`, `boot1` et `rpmb`. Selon la [documentation des attributs MMC de Linux](https://docs.kernel.org/6.1/driver-api/mmc/mmc-dev-attrs.html), `name`, `manfid` et `oemid` donnent le nom du produit, l’identifiant du fabricant et celui de l’OEM. Conservez-les avec la révision de carte, le lot et le journal de démarrage. Pour retrouver la référence complète, rapprochez l’étiquette de réception du relevé de placement. Le nom abrégé seul ne permet pas d’identifier A ou B avec certitude.

Si la boucle ne renvoie rien, vérifiez la présence de périphériques MMC dans `lsblk` et les droits de lecture de `device/type`. Un point d’interrogation indique un attribut illisible. Complétez ces informations avant de juger le composant de remplacement.

## Pourquoi une image de disque de 64 Go peut-elle dépasser la capacité d’une eMMC de 64 Go ?

Les nombres suivants sont fictifs et indépendants de A et B. Prenez une **image brute non compressée du disque entier préparée pour la carte cible**. Sur l’hôte, obtenez sa longueur en octets avec `stat -c %s board.img`. Sur la carte, relevez la colonne SIZE de l’eMMC principale dans `lsblk -b`. La taille d’une partition, l’espace libre du système de fichiers et la taille d’une archive ne conviennent pas à cette comparaison.

Passez en premier la longueur de l’image, puis la capacité du périphérique, en octets. Ce code Python 3 effectue uniquement le calcul.

```bash
python3 - 62914560000 62537072640 <<'PY'
import sys
image, target = map(int, sys.argv[1:])
if min(image, target) <= 0:
    raise SystemExit("Check both sizes")
gap = target - image
print(f"{gap:+d} bytes ({gap / 2**20:+.2f} MiB)")
print("TOO LARGE" if gap < 0 else "SIZE ONLY: OK")
PY
```

```text
-377487360 bytes (-360.00 MiB)
TOO LARGE
```

Il manque **360 MiB** dans la zone utilisateur. Même si le système de fichiers source contient des blocs libres, la copie intégrale dépasse la fin du support. Recréez le plan de partitionnement et l’image pour la plus petite capacité cible. Vérifiez la fin de la dernière partition et la position de la copie de secours de la GPT. Ne tronquez pas l’image. Une marge positive ou nulle confirme seulement que la longueur convient. Testez le démarrage séparément. Pour une image sparse ou une mise à jour, contrôlez les plages d’écriture de chaque partition après déploiement des données.

## Quelles preuves réunir pour la présérie ?

1. **Préparer un témoin.** Gardez la même révision de carte cible, le même micrologiciel de démarrage, le même noyau, le même arbre de périphériques et la même image. Conservez un exemplaire équipé du composant approuvé. Consignez les références, les lots, la capacité utilisateur en octets et le mode de bus négocié.
2. **Repérer la première anomalie.** Si la détection échoue parfois à froid, vérifiez la séquence d’alimentation, la réinitialisation et la détection par le chargeur. Si les délais expirent ou si des erreurs CRC apparaissent uniquement sous Linux, comparez le mode de bus et la charge, puis vérifiez l’alimentation et les signaux. Les [indicateurs de durée de vie EXT_CSD](/fr/articles/emmc-ext-csd-life-estimate-bands/) renseignent sur l’usure sans établir la compatibilité.
3. **Fixer les critères de réception.** Convenez au préalable du nombre d’échantillons, des températures, du nombre de démarrages à froid et de redémarrages à chaud, de la charge et du contrôle des données. Exigez la réussite de chaque démarrage prévu, la concordance des données et l’explication de toute expiration de délai ou erreur CRC. Pour S/A, joignez le rapport de compatibilité avec la cible. Précisez le responsable de l’approbation et les lots concernés.

## Quelle révision consulter ?

Source — *Rockchip EMMC Approved Vendor List*, Ver 1.98 (2026-08-28). La page 1 donne la version et la date, la page 2 la légende. La page 7 indique l’ajout du RK3572 dans la version 1.95. La page 19 présente les deux références par plateforme. Si une colonne manque dans une ancienne édition, consultez une édition plus récente. Son absence ne prouve aucune incompatibilité. Ces deux composants n’ont pas été testés sur carte pour cet article. Vérifiez la liste en vigueur et les rapports du projet avant de commander.
